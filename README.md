<div align="center">

<img src="icon.png" width="84" alt="Merino Dark" />

# Merino Dark

**冷静克制的深黑岩板 VS Code 暗色主题**

*A calm obsidian-slate dark theme for Visual Studio Code with layered UI surfaces, crisp syntax highlighting, and a calibrated 16-color terminal palette.*

[![VS Marketplace](https://flat.badgen.net/vs-marketplace/v/HUAYANGTIAN.merino-dark-rex?label=VS%20Marketplace&color=2f81f7&labelColor=131519)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex)
[![Installs](https://flat.badgen.net/vs-marketplace/i/HUAYANGTIAN.merino-dark-rex?label=Installs&color=3fb950&labelColor=131519)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex)
[![VS Code](https://flat.badgen.net/badge/VS%20Code/%5E1.60.0/2f81f7?labelColor=131519)](https://code.visualstudio.com/)
[![License](https://flat.badgen.net/badge/License/MIT/82878c?labelColor=131519)](LICENSE)

<br />

<img src="assets/preview.png" alt="Merino Dark preview in Visual Studio Code" width="100%" />

</div>

---

## 特性 · Highlights

- **克制的界面分层**：以深黑岩板为底，通过微妙的明度阶梯和 1px 细线区分画布、编辑器、侧边栏与浮层，长时间编码不刺眼。
- **清晰的代码可读性**：柔和冷白正文与电光蓝主强调色，搭配高辨识度的语法着色，避免高饱和度眩光。
- **完整终端色板**：内置 16 色 ANSI 终端配色，编辑器与集成终端视觉风格完全统一。
- **纯粹轻量**：仅包含颜色主题定义，无任何后台脚本或运行时依赖，零性能开销。

---

## 安装 · Installation

### 方式一：扩展商店（推荐）

在 VS Code 扩展面板（`⇧⌘X` / `Ctrl+Shift+X`）中搜索 **Merino Dark** 并点击安装，或直接访问 [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex)。

### 方式二：快速打开 / 命令行

在 VS Code 中按 `⌘P`（Windows / Linux 按 `Ctrl+P`）打开快速命令框，粘贴并回车：

```text
ext install HUAYANGTIAN.merino-dark-rex
```

或通过终端命令行安装：

```sh
code --install-extension HUAYANGTIAN.merino-dark-rex
```

### 启用主题 · Activate

1. 打开命令面板（`⇧⌘P` / `Ctrl+Shift+P`），输入 **Preferences: Color Theme**（或直接按 `⌘K ⌘T` / `Ctrl+K Ctrl+T`）。
2. 在列表中选择 **Merino Dark** 即可生效。

---

## 核心色板 · Color Palette

| 视觉层级 / Role | 色值 / Hex | 说明 / Usage |
| --- | --- | --- |
| 外框与面板 / Canvas & Panel | `#0c0e11` | 标题栏、状态栏、底部面板与非激活标签 |
| 编辑器与终端 / Editor & Terminal | `#0d1117` | 代码画布、集成终端与输入框 |
| 焦点工作面 / Active Surface | `#0f1319` | 当前行高亮、粘性滚动与次级画布 |
| 侧边栏 / Sidebar | `#131519` | 文件资源管理器与活动栏 |
| 浮层与弹窗 / Raised Surfaces | `#1e2023` | 命令面板、补全菜单、悬浮提示与通知 |
| 边框细线 / Hairlines | `#2e3135` · `#424549` | 1px 结构分隔线与交互控件轮廓 |
| 主文字 / Foreground | `#e6edf3` | 默认正文、代码与界面标题 |
| 强调色 / Accent | `#2f81f7` · `#3485fa` | 光标、激活指示条、主按钮与焦点边框 |

---

## 推荐搭配 · Recommended Setup

搭配以下字体与图标主题，可获得更完整的视觉体验：

- **字体**：[Maple Mono NF CN](https://github.com/subframe7536/maple-font)
- **图标**：[Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme)（建议将文件夹色设为 `#2f81f7`）

```jsonc
{
  "editor.fontFamily": "'Maple Mono NF CN', 'JetBrains Mono', monospace",
  "editor.fontLigatures": true,
  "workbench.iconTheme": "material-icon-theme",
  "material-icon-theme.folders.color": "#2f81f7"
}
```

---

## 反馈 · Feedback

如果在使用中遇到配色对比度问题、特定语言的语法高亮异常或改进建议，欢迎前往 [GitHub Issues](https://github.com/amm10090/merino-dark-vscode/issues) 反馈，附带 VS Code 版本、编程语言和截图会更便于定位。

---

## License

[MIT](LICENSE)
