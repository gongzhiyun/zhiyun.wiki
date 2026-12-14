# 升级兼容与排障手册 · Troubleshooting & Upgrades

本页汇总 Antigravity 升级后的自检步骤、常见现象排查与恢复方案。

---

## Antigravity 升级后会发生什么？

插件位于 `~/.gemini/config/plugins/agy-tools`，独立于 `/Applications/Antigravity.app`，因此**升级 Antigravity 不会删掉插件或偏好设置**。

| 风险层级 | 受影响范围 | 表现与处理 |
| :--- | :--- | :--- |
| **低风险** | 侧栏用量面板、偏好与壁纸文件 | 几乎不受升级影响，持续可用 |
| **中风险** | 新模型单价、新增英文 UI 词条 | 新模型显示「未计价」、新文案保持英文，均自动优雅降级 |
| **高风险** | 主窗口 DOM 挂载点与 CSS 选择器 | 若 Antigravity 改版了前端类名，顶栏/容量环/壁纸可能暂时不显示，不会影响应用稳定性 |

---

## 常见问题排查 · FAQ

### 1. 升级或重启后，顶栏条、容量环、壁纸和汉化都不见了
- **原因**：Antigravity 自动热更新重启，或通过原版图标启动时，进程未携带 `--remote-debugging-port=0` 参数。
- **解决**：按 `⌘Q` **完全退出** Antigravity，再通过 `~/Applications/Antigravity (知韫).app` 或终端命令重新启动：
  ```sh
  open /Applications/Antigravity.app --args --remote-debugging-address=127.0.0.1 --remote-debugging-port=0
  ```
- **验证**：在终端运行 `cat ~/Library/Application\ Support/Antigravity/DevToolsActivePort`，能看到一个端口号即表示调试接口已就绪。

### 2. 更新代码后没有生效
- 修改或 `git pull` 后，Node.js 后台进程仍运行旧代码。
- **解决**：在 Antigravity 的 MCP 设置中刷新/重启 `agy-tools_guanlan`，或完全退出重开 Antigravity。

### 3. 某些调用显示「未计价」或费用为 `—`
- **原因**：使用了内置单价表尚未收录的新模型，或会话首步即触发无前序模型的压缩步骤。
- **解决**：参考 [Token 统计与计价原理](Metrics-and-Pricing) 在 `usage.mjs` 的 `rates` 表添加该模型单价，或提交 [Model Pricing Issue](https://github.com/gongzhiyun/zhiyun/issues/new?template=model_pricing.yml)。

### 4. 主窗口配色看起来错乱或想完全恢复原生样式
- **界面一键还原**：打开知韫面板 → 点击右上角「主窗口主题」→ 点击 **「还原原主题」**。
- **极端手工恢复**：如果插件面板本身无法打开，可直接删除 `~/.gemini/antigravity/plugin_data/agy-tools/preferences.json`，并在 Antigravity 的 **Settings → Appearance** 重新选择原生浅色/深色主题。

### 5. 插件面板一直显示「暂时无法更新 / Unable to update」
1. 检查 Node.js 版本是否在 `22.5+`：`node -v`（过低版本缺少内置 `node:sqlite`）。
2. 在插件目录手动跑一次自检：
   ```sh
   cd ~/.gemini/config/plugins/agy-tools
   node --check server.mjs usage.mjs zh-cn.mjs widgets.mjs desktop.mjs
   node --test usage.test.mjs
   ```
3. 检查 Antigravity 的 MCP 服务器列表，确认 `agy-tools_guanlan` 处于在线状态。

### 6. Antigravity 大改版后如何定位失效的选择器？
由于代码已按职责拆分，排查只需对号入座：
- 顶栏条找不到挂载位置 → 检查 `widgets.mjs` 的 `[class*="@container/titlebar"]` 与会话路由 `/^\/c\/([a-f0-9-]{36})/`。
- 容量环找不到发送框 → 检查 `widgets.mjs` 的 `.surface-composer` 与 `[data-testid="send-button"]`。
- 壁纸或输入框背景未生效 → 检查 `server.mjs` `windowTheme()` 中的 `.agy-home`、`[data-testid="conversation-view"]`、`.agy-shell` 选择器。
- 欢迎带 Antigravity 版本号和截图提交 [Bug Report](https://github.com/gongzhiyun/zhiyun/issues/new?template=bug_report.yml)。
