<div align="center">

<img src="icon.png" width="84" alt="Merino Dark" />

# Merino Dark

**A calm, eye-friendly obsidian-slate dark theme for Visual Studio Code.**

*冷静克制的深黑岩板暗色主题 —— 细腻分层、语义高亮与完整终端色板。*

[![VS Marketplace](https://flat.badgen.net/vs-marketplace/v/HUAYANGTIAN.merino-dark-rex?label=VS%20Marketplace&color=2f81f7&labelColor=131519)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex)
[![Installs](https://flat.badgen.net/vs-marketplace/i/HUAYANGTIAN.merino-dark-rex?label=Installs&color=3fb950&labelColor=131519)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex)
[![Rate](https://flat.badgen.net/badge/Rate/%E2%98%85%E2%98%85%E2%98%85%E2%98%85%E2%98%85/e3b341?labelColor=131519)](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex&ssr=false#review-details)
[![License](https://flat.badgen.net/badge/License/MIT/82878c?labelColor=131519)](LICENSE)

<br />

<img src="assets/preview.png" alt="Merino Dark preview in Visual Studio Code" width="100%" />

</div>

---

## Highlights · 特性

- **6-step obsidian-slate surface ladder** — Subtle luminance stepping and crisp 1px hairlines cleanly separate shell, editor, sidebar, and overlays without muddy gray glare.
- **Full semantic & multi-language syntax** — Calibrated readability for TypeScript, JavaScript, Python, Rust, Go, JSON, HTML/JSX, CSS, and Markdown, plus 6-color bracket pairs.
- **Complete modern VS Code UI** — Styled end-to-end across Git Diff/Merge, Command Palette, Breadcrumbs, Sticky Scroll, Inlay Hints, Jupyter Notebooks, and AI Chat sidebars.
- **Calibrated 16-color ANSI terminal** — Glare-free terminal colors tuned directly against `#0d1117`.
- **Zero runtime overhead** — Pure color theme with no background scripts or extension dependencies.

---

## Dark & Light Pair · 明暗双色自动切换

Looking for a matching daytime theme? Pair **Merino Dark** with [**Merino Light**](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-light) ([GitHub](https://github.com/amm10090/merino-light-vscode)) so VS Code follows your OS appearance automatically:

<img src="assets/compare.png" alt="Merino Dark and Merino Light split comparison" width="100%" />

```sh
code --install-extension HUAYANGTIAN.merino-dark-rex
code --install-extension HUAYANGTIAN.merino-light
```

```jsonc
{
  "window.autoDetectColorScheme": true,
  "workbench.preferredDarkColorTheme": "Merino Dark",
  "workbench.preferredLightColorTheme": "Merino Light"
}
```

---

## Installation · 安装

### Visual Studio Marketplace

Search **Merino Dark** in the Extensions view (`⇧⌘X` / `Ctrl+Shift+X`), or open [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex).

### Quick Open / CLI

Press `⌘P` (`Ctrl+P` on Windows/Linux) and run:

```text
ext install HUAYANGTIAN.merino-dark-rex
```

Or via terminal:

```sh
code --install-extension HUAYANGTIAN.merino-dark-rex
```

### Activate · 启用主题

Press `⌘K ⌘T` (`Ctrl+K Ctrl+T` on Windows/Linux) or open the Command Palette → **Preferences: Color Theme** → select **Merino Dark**.

---

## Color Palette · 核心色板

| Role / 视觉层级 | Hex / 色值 | Usage / 说明 |
| --- | --- | --- |
| Canvas & Panel / 外框与面板 | `#0c0e11` | Title bar, status bar, panel, inactive tabs |
| Editor & Terminal / 编辑器与终端 | `#0d1117` | Code editor, integrated terminal, inputs |
| Active Surface / 焦点工作面 | `#0f1319` | Active line highlight, sticky scroll, notebook output |
| Sidebar / 侧边栏 | `#131519` | Explorer, activity bar, chat request cards |
| Raised Surfaces / 浮层与弹窗 | `#1e2023` | Command palette, suggestions, hovers, inline chat |
| Hairlines / 边框细线 | `#2e3135` · `#424549` | 1px structural dividers and interactive outlines |
| Foreground / 主文字 | `#e6edf3` | Primary ink for code and UI labels |
| Accent / 强调色 | `#2f81f7` · `#3485fa` | Cursor, active indicators, focus rings, primary actions |

---

## Recommended Setup · 推荐搭配

- **Font**: [Maple Mono NF CN](https://github.com/subframe7536/maple-font)
- **Icons**: [Material Icon Theme](https://marketplace.visualstudio.com/items?itemName=PKief.material-icon-theme) (folder color `#2f81f7`)

```jsonc
{
  "editor.fontFamily": "'Maple Mono NF CN', 'JetBrains Mono', monospace",
  "editor.fontLigatures": true,
  "workbench.iconTheme": "material-icon-theme",
  "material-icon-theme.folders.color": "#2f81f7"
}
```

---

## Feedback & Reviews · 反馈与评分

- **Enjoying Merino Dark?** A quick [★★★★★ review on the Marketplace](https://marketplace.visualstudio.com/items?itemName=HUAYANGTIAN.merino-dark-rex&ssr=false#review-details) helps more developers discover the theme.
- **Spotted a contrast or language token issue?** Open an issue on [GitHub Issues](https://github.com/amm10090/merino-dark-vscode/issues) with your VS Code version, language, and a screenshot — fixes ship quickly.

---

## License

[MIT](LICENSE)
