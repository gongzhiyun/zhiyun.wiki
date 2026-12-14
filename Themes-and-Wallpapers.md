# 宋式主题与壁纸指南 · Themes & Wallpapers

知韫内置三套南宋克制极简美学主题，将 **Antigravity 原生主题种子（`config.json`）**、**主窗口实景壁纸与阅读遮罩（`server.mjs`）**、**顶栏/容量环组件（`widgets.mjs`）** 与 **跨会话面板（`dashboard.html`）** 统一在同一套矿物色板体系下。

---

## 三套色板规格 · Palette Specifications

| 维度 | 汝青 · 雨过天青 (`jade`) | 秋山 · 秋山暮霭 (`amber`) | 松烟 · 松烟月色 (`ink`) |
| :--- | :--- | :--- | :--- |
| **模式** | 浅色 Light | 浅色 Light | 深色 Dark |
| **主画布背景** (`background`) | `#f0f4f2` | `#f8f3ea` | `#101b24` |
| **侧边栏背景** (`sidebar`) | `#e7efec` | `#f2eadc` | `#101c28` |
| **浮层卡片面** (`surface`) | `#fafcfb` | `#fffdf8` | `#162430` |
| **主文字墨色** (`foreground`) | `#162725` | `#2c2017` | `#edf2f6` |
| **主强调色** (`primary`) | `#1c6459` | `#945618` | `#8bd0cf` |
| **强调色反白文字** | `#f5fcfb` | `#fffcf7` | `#0d2124` |
| **代码前景色** | `#19584f` | `#7b4816` | `#bedfe0` |
| **金/暖点缀** (`gold`) | `#826938` | `#bd8028` | `#ebb566` |
| **青瓷辅色** (`celadon`) | `#7eb2a6` | `#6b8779` | `#5ea8b5` |

所有前景色与背景色组合均经过 WCAG 对比度校验（全部 `≥ 5.06:1` AA 以上，正文墨色 `14–15.6:1`，深色按钮 `≥ 7.0:1` AAA）。

### 壁纸构图与设计语法

<table>
  <tr>
    <td align="center" width="33.3%">
      <img src="https://raw.githubusercontent.com/gongzhiyun/zhiyun/main/assets/jade.webp" alt="汝青" /><br/>
      <b>assets/jade.webp</b>（74 KB）
    </td>
    <td align="center" width="33.3%">
      <img src="https://raw.githubusercontent.com/gongzhiyun/zhiyun/main/assets/amber.webp" alt="秋山" /><br/>
      <b>assets/amber.webp</b>（94 KB）
    </td>
    <td align="center" width="33.3%">
      <img src="https://raw.githubusercontent.com/gongzhiyun/zhiyun/main/assets/ink.webp" alt="松烟" /><br/>
      <b>assets/ink.webp</b>（68 KB）
    </td>
  </tr>
</table>

三幅 16:9 壁纸均遵循统一的宋画留白构图：
- **中心 60%+ 低频静水/晨雾留白**：确保首页标题、输入框和对话文字不与背景纹理打架。
- **左枝右榭不对称构图**：视觉重心放在左右边缘，即使在对话区中央加淡化遮罩，边缘仍能透出水面、檐角与灯影。

---

## 首页与对话区遮罩机制 · Home vs. Chat Veil Choreography

用户调节的「图片不透明度 `opacity`（`0–100`）」不会简单套在整张图上，而是通过 `windowTheme()` 中的 `veil(weight, floor, color)` 公式，为**首页**与**对话区**分别生成差异化遮罩：

- **首页（`.agy-home`）**：在中心问候语后方叠加一层柔和椭圆光晕（深色模式设下限 `floor: 46`，浅色 `floor: 24`），即使把不透明度拉到 `97%`，白色/深墨衬线标题与毛玻璃输入框仍清晰可读。
- **对话区（`[data-testid="conversation-view"]`）**：使用水平 7 段对称渐变，中间正文阅读走廊保持高不透明护眼底色（深色 `floor: 84`，浅色 `floor: 88`），两侧边缘温和透出风景壁纸。

> `usage.test.mjs` 内置自动化校验，确保主题工作室弹窗的预览遮罩与主窗口 `server.mjs` 的真实遮罩公式和 7 组核心色值严格一致。

---

## 自选本机壁纸 · Custom Wallpapers

在主题工作室点击「自选图片」选择本机 JPG、PNG 或 WebP 文件时：
1. 前端在 `<canvas>` 中按最大边 `2240px` 等比缩放，以 WebP 质量 `0.85`（超 2 MB 自动降到 `0.58`）编码。
2. 后端 `server.mjs` 严格校验 `data:image/webp;base64,` 前缀、`≤ 2 MB` 体积及 `RIFF`/`WEBP` 魔数头。
3. 校验通过后以 `0o600` 权限原子写入 `~/.gemini/antigravity/plugin_data/agy-tools/wallpaper.webp`，**原图不会被修改或移动**。

---

## 主窗口与面板分离换肤 · Independent Panel Skin

- 面板默认「跟随主窗口主题（`panel: "auto"`）」。
- 点击面板右上角双色圆点，可单独为知韫面板切换「汝青 / 秋山 / 松烟」，**不会影响** Antigravity 主窗口的配色、壁纸与不透明度。
- 在深色面板中打开主题工作室草拟浅色主题（例如 `ink` 面板预览 `amber`）时，弹窗会自动切换高对比度深壳高亮色（`studioDark` / `skyDark`），避免浅色主题的深琥珀色在深背景上看不清。
