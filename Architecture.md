# 系统架构与安全边界 · Architecture & Security

知韫采用**纯 ESM、零外部依赖、按职责严格隔离**的架构设计。

---

## 整体数据流 · System Architecture

```mermaid
flowchart LR
  subgraph Host["Antigravity Desktop (macOS)"]
    UI["Main Window DOM"]
    MCPHost["MCP Apps Host (Iframe)"]
    Hub["Local LanguageServer Hub (127.0.0.1)"]
    Files[("~/.gemini/antigravity/\ntranscripts · sqlite · ledger")]
    Cfg[("~/.gemini/config/\nconfig.json")]
  end

  subgraph Plugin["Zhiyun Plugin (server.mjs)"]
    SRV["server.mjs\nMCP JSON-RPC · Theme Config"]
    USG["usage.mjs\nScanner · Pricing · Hydrator"]
    DASH["dashboard.html\nUsage Panel & Theme Studio"]
    DESK["desktop.mjs\nCDP Bridge (127.0.0.1)"]
    WID["widgets.mjs\nTitlebar & Capacity Ring"]
    ZH["zh-cn.mjs\n2,520-phrase DOM Translator"]
  end

  MCPHost <-->|"stdio JSON-RPC"| SRV
  SRV -->|"inline HTML + WebP"| DASH
  DASH -->|"read_usage / set_appearance"| SRV
  SRV -->|"usageAsync()"| USG
  SRV -->|"atomic 0o600 write + rollback"| Cfg
  USG -->|"read-only"| Files
  USG -->|"HTTP 127.0.0.1"| Hub

  SRV -->|"desktopAppearance()"| DESK
  DESK -->|"conversationUsage()"| USG
  DESK -.->|"CDP Isolated World"| UI
  WID -.->|"injected"| UI
  ZH -.->|"injected"| UI
```

---

## 模块职责一览 · Module Breakdown

| 模块 | 行数 | 运行环境 | 职责说明 |
| :--- | :---: | :--- | :--- |
| `server.mjs` | ~405 | Node.js | MCP JSON-RPC 服务端（`open_usage`、`read_usage`、`set_appearance`）；写操作走串行队列、只读并发；原子写入与失败回滚 `config.json`；生成主窗口主题 CSS |
| `usage.mjs` | ~506 | Node.js | 按 `mtime/size` 缓存解析 JSONL；单会话快速扫描 `scan(0, session)`；SQLite 只读查询会话名；Hub 元数据增量补全与过期缓存清理 |
| `dashboard.html` | ~1894 | 沙盒 Iframe | 单文件内联 HTML/CSS/JS，零外部请求；跨会话筛选排序、展开详情、皮肤下拉与主题工作室弹窗 |
| `desktop.mjs` | ~185 | Node.js (macOS) | 读取 `DevToolsActivePort` 与本地 `hub_<port>.json`，通过 CDP 隔离世界注入样式/组件/汉化，带异常保护与轮询防重入锁 |
| `widgets.mjs` | ~574 | 浏览器隔离世界 | 零 Node 依赖；Closed Shadow DOM 封装顶栏实时调用条、Top-Layer Popover 明细与发送键旁上下文容量环 |
| `zh-cn.mjs` | ~2752 | 浏览器隔离世界 | 零 Node 依赖；2,520 条英文→简体中文词表与 `MutationObserver`，通过 `WeakMap` 记录原文以支持一键无损切回英文 |
| `usage.test.mjs` | ~250 | `node:test` | 10 组零依赖自动化测试，覆盖计价、压缩继承、proto3 反推、耗时排序、配置损坏自愈/回滚、单会话扫描与前后端配色/遮罩同步 |

---

## 安全与隐私设计边界 · Security Boundaries

1. **隔离世界注入（Isolated World）**：`desktop.mjs` 通过 `Page.createIsolatedWorld` 创建独立 JS 上下文（`guanlan.zh-cn`），仅对来源匹配本机 `hub_<port>.json` 的顶层窗口生效，绝不触碰网页内容、内嵌浏览器或第三方 iframe。
2. **零凭据泄漏到页面**：Hub 的 `csrfToken` 仅在 Node.js 进程内用于查询 `127.0.0.1`，绝不传入浏览器页面或 `dashboard.html`。
3. **严格数据脱敏**：面板和 MCP 响应只传递数值指标、脱敏后的文件名（不含绝对路径）与会话标题，不读取也不传输任何对话正文或命令参数。
4. **原子写入与失败回滚**：修改 `~/.gemini/config/config.json` 与 `preferences.json` 均通过 `pid.tmp` + `renameSync`（`0o600` 权限）完成；并在写入前校验 `config.json` 未被外部并发改写，写入失败时自动将 `preferences.json` 回滚至原状。
5. **上传图片强校验**：自选壁纸校验 `data:image/webp;base64,` 前缀、2 MB 上限与 `RIFF`/`WEBP` 文件头魔数；注入 CSS 时只使用 base64 编码字符串，杜绝 CSS 注入。
