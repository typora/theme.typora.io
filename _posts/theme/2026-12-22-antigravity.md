---
layout: theme
title: Antigravity
category: theme
homepage: https://github.com/XVSHIFU/antigravity-typora-theme
download: https://github.com/XVSHIFU/antigravity-typora-theme/releases/latest/download/antigravity-typora-theme.zip
built-in: false
author: XVSHIFU
author_url: https://github.com/XVSHIFU
thumbnail: antigravity.png
description: A clean light and dark Typora theme pair built around a 90-8-2 Prismatic Aura and Dark Pixel color system, with 238 symmetric rule blocks, refined English/CJK typography, and native light/dark Mermaid diagrams.
tags: [light, dark, modern, minimal, cjk, code, mermaid, technical-writing]
typora-root-url: ../../
typora-copy-images-to: ../../media/theme/antigravity
---

# Antigravity

**Antigravity** is a light and dark Typora theme pair (**Antigravity Light** & **Antigravity Dark**) designed for distraction-free long-form writing and technical documentation. Both variants follow a strict **90-8-2 color ratio**: 90% clean neutral canvas (#fbfcfe air white / #0b0e14 deep space void), 8% restrained top-of-document aurora atmosphere, and 2% high-purity six-step spectrum accents for syntax, callouts, and focus states.

Antigravity is an independent community theme inspired by the Prismatic Aura and Dark Pixel visual style of Google Antigravity. It is not affiliated with or endorsed by Google.

![Antigravity Light and Dark overview](/media/theme/antigravity/overview.png)

## Highlights

- **100% Light & Dark Symmetry:** `antigravity-light.css` and `antigravity-dark.css` maintain 238 paired selector blocks in identical order with zero dangling CSS variables, making customization predictable across both modes.
- **Zero External Network Dependencies:** Pure self-contained CSS with no remote CDN font imports. Prefers modern sans-serif (Noto Sans, Noto Sans SC, Inter, PingFang SC) and CJK-aligned monospace (Maple Mono, Cascadia Code, JetBrains Mono) with clean system fallbacks.
- **Complete Markdown & UI Coverage:** Headings with subtle gradient H1 rules, inset pill bars for blockquotes and all five GitHub-style alerts (NOTE, TIP, IMPORTANT, WARNING, CAUTION), focused code-block prism glow, six-step CodeMirror syntax highlighting, long-code table wrapping, task lists, footnotes, LaTeX/MathJax, focus mode, source code mode, and Windows Seamless title bar alignment.
- **Native Light & Dark Mermaid Diagrams:** Uses Typora's --mermaid-theme (default / dark) plus tailored styling for flowcharts, sequence diagrams, state diagrams, class diagrams (class / classDiagram), ER diagrams, and six-step spectrum pie charts.
- **High-Contrast Print & PDF Export:** `antigravity-dark.css` overrides all :root color tokens in @media print so dark-mode documents export cleanly onto white paper without invisible headings or dark code slabs.

## Screenshots

### Antigravity Light (Prismatic Aura)

![Antigravity Light reading view](/media/theme/antigravity/light-reading.png)

![Antigravity Light code and table](/media/theme/antigravity/light-code-table.png)

![Antigravity Light math and Mermaid](/media/theme/antigravity/light-mermaid.png)

### Antigravity Dark (Dark Prismatic Pixel)

![Antigravity Dark reading view](/media/theme/antigravity/dark-reading.png)

![Antigravity Dark alerts](/media/theme/antigravity/dark-alerts.png)

![Antigravity Dark code and table](/media/theme/antigravity/dark-code-table.png)

![Antigravity Dark Mermaid diagrams](/media/theme/antigravity/dark-mermaid.png)

## Installation

1. Click **Download** above to get `antigravity-typora-theme.zip` and extract it.
2. In Typora, open **Preferences → Appearance → Open Theme Folder**.
3. Copy `antigravity-light.css` and `antigravity-dark.css` into the theme folder.
4. Restart Typora and select **Antigravity Light** or **Antigravity Dark** from the **Themes** menu. For the most integrated look on Windows, enable the **Unibody / Seamless** window style and restart Typora.

## Compatibility

Designed and tested on **Windows** with **Typora 1.13.x** in both Light and Dark variants (including Unibody/Seamless window mode, focus mode, source mode, and Mermaid diagrams). Includes macOS seamless compatibility rules, though macOS and Linux have not yet been tested directly.

## License

Released under the [MIT License](https://github.com/XVSHIFU/antigravity-typora-theme/blob/main/LICENSE) by [XVSHIFU](https://github.com/XVSHIFU).