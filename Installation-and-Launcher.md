# 安装与 macOS 启动器 · Installation & Launcher

本页详细介绍知韫（Zhiyun）的所有安装方式、macOS 专用启动器制作、本地开发软链接以及安全卸载流程。

---

## 前置要求 · Requirements

| 组件 | 最低版本 | 说明 |
| :--- | :--- | :--- |
| **Antigravity Desktop** | `2.34+` | 当前已在 macOS `2.40.0` 验证 |
| **Node.js** | `22.5+` | 使用内置 `node:sqlite` 与 `WebSocket`，零 npm 依赖 |
| **操作系统** | macOS（完整功能） | 用量面板与原生配色跨平台可用；顶栏条、容量环、实景壁纸与主窗口汉化依赖 macOS 本机 CDP |

检查本机 Node 版本：

```sh
node -v   # 需输出 v22.5.0 或更高版本
```

---

## 方式一：让 Antigravity 一键安装（推荐）

打开 Antigravity 新对话，直接发送以下任一提示词：

**中文提示词：**

```text
帮我安装开源插件「知韫 (Zhiyun)」：
1. 将 https://github.com/gongzhiyun/zhiyun.git 克隆到 ~/.gemini/config/plugins/agy-tools（确保 plugin.json 在目录第一层）。
2. 检查 Node.js 版本是否为 22.5+，并运行 node --test usage.test.mjs 验证。
3. 如果当前是 macOS，帮我在 ~/Applications/ 创建一个「Antigravity (知韫).app」启动器，内部执行：
   /usr/bin/open /Applications/Antigravity.app --args --remote-debugging-address=127.0.0.1 --remote-debugging-port=0
```

**English prompt:**

```text
Install the open-source Zhiyun plugin for me:
1. Clone https://github.com/gongzhiyun/zhiyun.git into ~/.gemini/config/plugins/agy-tools (with plugin.json at the top level).
2. Verify Node.js is 22.5+ and run `node --test usage.test.mjs`.
3. If I'm on macOS, create an `Antigravity (Zhiyun).app` launcher in `~/Applications/` that runs:
   /usr/bin/open /Applications/Antigravity.app --args --remote-debugging-address=127.0.0.1 --remote-debugging-port=0
```

---

## 方式二：手动终端安装 · Manual Install

```sh
git clone https://github.com/gongzhiyun/zhiyun.git ~/.gemini/config/plugins/agy-tools
cd ~/.gemini/config/plugins/agy-tools
node --test usage.test.mjs
```

> **目录名提示**：插件的内部唯一标识在 `plugin.json` 中为 `agy-tools`。克隆到 `~/.gemini/config/plugins/agy-tools` 后，Antigravity 会在 **自定义 → 插件（Customizations → Plugins）** 自动发现它。

---

## 制作 macOS 专属启动器 · Creating the macOS `.app` Launcher

为了避免每次都打开终端敲 `--remote-debugging-port=0`，可以在 `~/Applications/` 创建一个极简原生 `.app` 包（可在 Spotlight、访达或程序坞直接点击启动）：

```sh
APP="$HOME/Applications/Antigravity (知韫).app"
mkdir -p "$APP/Contents/MacOS"

cat > "$APP/Contents/MacOS/launch" <<'EOF'
#!/bin/sh
exec /usr/bin/open /Applications/Antigravity.app --args --remote-debugging-address=127.0.0.1 --remote-debugging-port=0
EOF
chmod +x "$APP/Contents/MacOS/launch"

cat > "$APP/Contents/Info.plist" <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>CFBundleExecutable</key><string>launch</string>
  <key>CFBundleIdentifier</key><string>local.zhiyun.antigravity-launcher</string>
  <key>CFBundleName</key><string>Antigravity (知韫)</string>
  <key>CFBundlePackageType</key><string>APPL</string>
  <key>CFBundleVersion</key><string>1.0</string>
</dict></plist>
EOF
```

首次使用前，请先按 `⌘Q` **完全退出**已运行的 Antigravity，再双击启动 `~/Applications/Antigravity (知韫).app`。

### 安全性说明
- `--remote-debugging-address=127.0.0.1` 限制调试接口**仅本机回环可访问**，外部局域网无法连接。
- `--remote-debugging-port=0` 让系统分配随机空闲端口，并由 Antigravity 写入 `~/Library/Application Support/Antigravity/DevToolsActivePort`，应用退出即销毁。

---

## 开发者软链接模式 · Developer Symlink Mode

如果你希望在自己的代码目录开发调试知韫：

```sh
git clone git@github.com:gongzhiyun/zhiyun.git ~/agy-tools
ln -s ~/agy-tools ~/.gemini/config/plugins/agy-tools
```

- 修改 `dashboard.html`：关闭并重新打开右侧知韫面板即可生效。
- 修改 `server.mjs` / `usage.mjs` / `desktop.mjs` / `widgets.mjs` / `zh-cn.mjs`：在 Antigravity 的 MCP 设置中刷新 `agy-tools_guanlan`（或重启应用）即可生效。

---

## 更新与安全卸载 · Updating & Uninstalling

### 更新
```sh
cd ~/.gemini/config/plugins/agy-tools && git pull
node --test usage.test.mjs
```
然后在 MCP 设置中刷新 `agy-tools_guanlan` 或重启 Antigravity。

### 安全卸载
1. **先还原主题**：打开知韫面板 → 点击右上角「主窗口主题」→ 点击 **「还原原主题」**，将 `~/.gemini/config/config.json` 恢复为首次应用前的原生配色。
2. **移除插件**：在左侧 **自定义 → 插件** 中卸载，或直接执行：
   ```sh
   rm -rf ~/.gemini/config/plugins/agy-tools
   rm -rf ~/.gemini/antigravity/plugin_data/agy-tools
   rm -rf "$HOME/Applications/Antigravity (知韫).app"
   ```
