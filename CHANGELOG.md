# Change Log

## 1.1.1 — 2026-12-16

- **Added** full Jupyter Notebook (`notebook.*`) and AI / Inline Chat (`chat.*`, `inlineChat.*`) UI styling
- **Added** dedicated syntax and semantic token rules for Python (decorators, magic methods, `self`, string prefixes), Rust (lifetimes, macros, attributes, primitive types), and Go (packages, built-in types & functions)
- **Improved** Marketplace discoverability keywords, English-first bilingual README, Dark × Light split showcase, auto-switch guide, and direct review link

## 1.1.0 — 2026-12-16

- **Fixed** unreadable opaque white `editor.selectionBackground`; switched to translucent accent blue (`#2f81f74d`)
- **Fixed** `markup.italic` rendering as bold in Markdown; split bold, italic, bold-italic, and strikethrough rules
- **Fixed** deprecated indent guide keys (`editorIndentGuide.background1` / `activeBackground1`)
- **Aligned** full 6-step surface ladder (`#0c0e11` → `#0d1117` → `#0f1319` → `#131519` → `#1e2023` → `#222427`), dual hairline hierarchy (`#2e3135` / `#424549`), semantic containers, and high-contrast dark ink (`#0d1117`) on solid accent fills
- **Added** semantic highlighting (`semanticHighlighting: true`) and expanded syntax rules for JSON, HTML/JSX, CSS, Markdown, decorators, and template expressions
- **Added** modern VS Code UI coverage: active line highlight, Git diff & merge editor, Quick Input / Command Palette, breadcrumbs, sticky scroll, inlay hints, input validation, and 6-color bracket pair highlighting
- **Updated** display name and theme picker label to `Merino Dark` while preserving backward-compatible theme ID

## 1.0.0 — 2026-11-01

- Initial release of Merino Dark for Visual Studio Code
- Layered dark UI tokens, syntax highlighting rules, and 16-color ANSI terminal palette
- Marketplace publisher: `HUAYANGTIAN`
