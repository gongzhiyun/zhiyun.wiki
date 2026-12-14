# Token 统计与计价原理 · Metrics & Pricing

本页说明知韫的数据采集来源、为何只呈现 `输入 / 思考 / 输出` 而不汇总总 Token、实时思考 Token 的补全机制，以及模型单价扩展方法。

---

## 为什么不统计「总 Token」？

在开启 Prompt Caching（提示词缓存）和 Extended Thinking（深度思考）的 Agent 对话中，把输入、缓存读取、思考和输出直接相加成一个「总 Token」会严重失真：
- 缓存读取的单价往往只有未缓存输入的 `1/20`、输出的 `1/100`。
- 一轮 300k 缓存命中 + 500 输出的调用，与一轮 20k 输出的调用，在总 Token 上差 15 倍，但费用可能反而更低。

因此知韫在所有界面（顶栏调用条、明细弹窗、跨会话面板、MCP 文本摘要）均严格统一为对齐的 **`输入 / 思考 / 输出`** 三元组（`k` / `M` 单位，悬停查看精确整数）：

| 字段 | 含义 |
| :--- | :--- |
| **输入 (`Input`)** | `未缓存输入 (input_tokens) + 缓存读取 (cache_read_tokens)` |
| **思考 (`Think`)** | 模型内部推理消耗的 Token（原生日志未拆分时显示 `—`） |
| **输出 (`Output`)** | 当记录含思考拆分时仅计**正文响应 Token**（避免与思考重复计算）；未拆分时为总输出 Token |
| **缓存命中率** | `cache_read / (input + cache_read)`；跨多条调用汇总时先各自求和再除 |

### `k` / `M` 进位边界规则
全局统一使用 `fmtTok()`（已由 `usage.test.mjs` 覆盖）：
- `< 1,000`：原始整数（如 `74`、`999`）
- `1,000 – 999,949`：保留 1 位小数的 `k`（如 `1.0k`、`308.9k`、`999.9k`）
- `999,950 – 9,994,999`：保留 2 位小数的 `M`（如 `1.00M`、`1.51M`）
- `≥ 9,995,000`：保留 1 位小数的 `M`（如 `10.0M`）

---

## 数据来源与融合策略 · Data Sources & Merging

知韫按优先级融合四处本机只读数据源：

1. **原生对话日志**：`~/.gemini/antigravity/brain/<session>/.system_generated/logs/transcript_full.jsonl`（不存在时降级读 `transcript.jsonl`）——提供步骤、时间、模型名、未缓存输入、缓存读取、输出与工具/文件事件。
2. **本机 Hub 元数据 RPC**：`GetCascadeTrajectoryGeneratorMetadata`（仅向 `127.0.0.1` 的本机 Hub 请求，`includeMessages: false`）——增量补全：
   - 思考与正文拆分：`thinkingOutputTokens` / `responseOutputTokens`
   - 延迟与速率：`timeToFirstToken`、`streamingDuration`、平均输出速度 `tok/s`
   - 上下文容量构成：`contextWindowMetadata`
3. **本机账本（可选）**：若存在 `~/.gemini/antigravity/pricing_ledger_v1.json`，在 `input`、`cache`、`output` 三数完全相等时关联其已结算金额与历史耗时。
4. **会话标题索引**：只读打开 `~/.gemini/antigravity/conversation_summaries.db`，获取重命名后的对话标题、子智能体名称与父会话关系。

### Proto3 省略零值的思考 Token 反推
Protobuf 3 序列化时会省略值为 `0` 的整数场（例如有思考无正文工具调用时省略 `responseOutputTokens`，或无思考直接回复时省略 `thinkingOutputTokens`）。`usage.mjs` 的 `recordMetadata()` 在存在任意一侧拆分字段时自动通过 `outputTokens` 反推另一侧为 `0`，彻底避免思考列误显 `—`。

---

## 参考费用计算与特殊场景

### 计价优先级
1. 若本机账本已有已结算美元金额 → 直接采用（不带 `~`，标注「本机账本」）。
2. 否则按模型名查内置公开单价表计算：`(input × 输入单价 + cache × 缓存单价 + output × 输出单价) / 1e6`，金额前标 **`~`**（标注「公开价估算」）。
3. 低于 `$0.0001` 的非零金额自动切换 6 位小数展示（避免四舍五入成 `$0.0000`）。

### 特殊模型与压缩步骤处理
- **`-tiered` 路由变体**：例如子智能体日志中的 `gemini-4-hydrogen-tiered-high`，提取 `modelKey` 时同时剥离思考强度后缀（`-xhigh/-high/-medium/-low`）与 `-tiered`，归并到 `gemini-4-hydrogen` 按标准公开价估算，并在界面显示为 `Gemini 4 Hydrogen (High)`。
- **`/compact` 上下文压缩（`CHECKPOINT`）**：Antigravity 写入的压缩步骤日志通常缺少 `model` 字段。知韫在解析同一会话时，会让缺少模型的 `CHECKPOINT` 自动继承该会话前一次调用的 `modelKey` 用于费用估算，同时保留空显示名使其在列表中继续标示为「上下文压缩」。

---

## 如何为新模型补充单价

当 Antigravity 上线新模型并显示「未计价」时，只需三步：

1. 查看原生日志中该调用的 `model` 字段，去掉思考强度和 `-tiered` 后缀得到 `modelKey`（例如 `gemini-5-pro`）。
2. 打开 `usage.mjs`，在 `rates` Map 中添加一行 `[未缓存输入, 缓存读取, 输出]`（美元／百万 Token）：
   ```js
   const rates = new Map([
     ['gemini-4-neon', [3, .15, 15]],
     ['gemini-5-pro', [3.5, .175, 17.5]], // 示例
   ])
   ```
3. 同步更新 `README.md` / `README.en.md` 单价表，并运行 `node --test usage.test.mjs`。
