---
layout: theme
title: Animal Forest
category: theme
homepage: https://github.com/ZhengYu33/typora-theme-animal-forest
download: https://github.com/ZhengYu33/typora-theme-animal-forest/archive/refs/heads/main.zip
author: ZhengYu33
author_url: https://github.com/ZhengYu33
thumbnail: animal-forest.png
preview: animal-forest.png
description: A light Typora theme with warm parchment paper, mint-tea accents and the LXGW WenKai handwriting typeface — calm headings, guided lists, card tables and a cozy sidebar.
tags: [light, paper, wenkai, handwriting, cjk, animal-island-ui]
built-in: false
typora-root-url: ../../
typora-copy-images-to: ../../media/theme/animal-forest
---

# Animal Forest

> A light Typora theme with warm parchment paper, mint-tea accents and the **LXGW WenKai (霞鹜文楷)** handwriting typeface.

[⭐ GitHub Repository](https://github.com/ZhengYu33/typora-theme-animal-forest) | [⬇️ Download Theme (ZIP)](https://github.com/ZhengYu33/typora-theme-animal-forest/archive/refs/heads/main.zip)

---

## Visual Showcase

![Animal Forest — headings and inline styles](/media/theme/animal-forest/hero.png)

### A Calm Desk by the Sea

Animal Forest is built on three quiet materials: **cream parchment**, **mint tea** and a **good pen**. Body text sits in warm brown (`#725d42`) on `#f8f8f0` paper with a faint polka-dot wallpaper, while links and inline code sink to a deep teal (`#0b7d73`) that stays above 4.5:1 contrast.

- **Headings** each have a voice of their own — a centred H1 with a short golden rule, an H2 with a mint dot, an H3 teal capsule, an H4 sand tag, softer brown H5 and a tiny hollow-dot H6.
- **Inline styles** cover links, bold (with a thin same-colour stroke so WenKai's Medium weight still reads as bold), italic, `inline code` pills, ==highlights==, `kbd` keys, strikethrough, underline and footnotes.

---

### Lists That Keep Their Place

![Ordered, unordered and task lists with guide lines](/media/theme/animal-forest/lists.png)

- Ordered lists count **1. → a. → i.** across three levels, with a slim vertical guide line linking each nest.
- Unordered lists use mint dots and the same guide lines, so deep outlines never drift.
- Task lists render as ticked paper checkboxes.

---

### Quotes, Notes & Folding

![Blockquotes, five alert tones and a folding block](/media/theme/animal-forest/blocks.png)

- Blockquotes are **mint paper cards** with soft dots and rounded corners; a nested quote falls back to plain paper with a dashed border.
- All **five alert types** (note, tip, important, warning, caution) keep their own fill, border and label colour.
- `<details>` blocks open onto white paper under a warm sand summary strip.

---

### Tables & Code

![Rounded rice-paper tables and an espresso code block](/media/theme/animal-forest/tables-code.png)

- Tables sit inside a rounded rice-paper card (`#f7f3df`) with 6 px inner padding, dotted row rules, gentle zebra striping and a sand capsule on hover.
- Code blocks are deep espresso panels with no heavy drop shadow; comments and line numbers stay readable, and `tab-size` is 4.

---

### Images, Rules & Footnotes

![Standalone image in a light frame, wavy rule and footnotes](/media/theme/animal-forest/images-rules.png)

- Only standalone images receive the light paper frame (10 px mount, 12 px radius, soft shadow); inline badges and icons stay untouched.
- Horizontal rules are drawn with an alpha mask, so the wave follows `--primary-color`.
- Footnote references are mint capsules; horizontal rules and footnotes keep their own quieter styles.

---

### The Sidebar

![Outline and file list in the theme sidebar](/media/theme/animal-forest/sidebar.png)

- Outline items are joined by guide lines and truncated with ellipses at every depth.
- The active outline row and the active file both use a deep ink-teal fill with white text, so “where am I” is obvious at a glance.
- The file search box, file list, dates and folder paths are all restyled to the warm palette.

---

## ✨ Features

- 🎨 **Paper & mint palette** — one `:root` block at the top of `animal-forest.css` holds every colour; change a variable and the whole theme follows.
- ✍️ **Bundled LXGW WenKai (Regular + Medium)** with SIL OFL 1.1 licence included; if you already have WenKai installed system-wide, that copy is used first.
- 🀄 **CJK-first typography** — Chinese and Latin share one handwritten family, with deliberate sizes and line heights for long-form reading.
- 📑 **Rich Markdown coverage** — headings H1–H6, lists, task lists, blockquotes, alerts, tables, code fences, inline code, images, horizontal rules, footnotes, TOC, `<details>`, YAML front matter.
- 🧭 **Styled sidebar** — outline, files, search and hover states follow the same palette.
- 🖨️ **Print-friendly** — a dedicated print stylesheet keeps tables and code blocks from splitting awkwardly.
- 📱 **Small-window tweaks** — padding and indentation step down below 920 px and 720 px.

---

## 📦 Installation

1. Download the theme archive **[main.zip](https://github.com/ZhengYu33/typora-theme-animal-forest/archive/refs/heads/main.zip)** (or clone the repository).
2. In Typora, open the theme folder:
   - **Windows / Linux**: `File → Preferences → Appearance → Open Theme Folder`
   - **macOS**: `Typora → Preferences → Appearance → Open Theme Folder`
3. Copy these two items into the opened folder, side by side:
   - `animal-forest.css`
   - `animal-forest/` (contains the base stylesheet and the two font files)
4. Restart Typora, then choose **Animal Forest** from the `Themes` menu.

> The ZIP also contains `README.md`, `LICENSE` and `screenshots/` — those are documentation only and do not need to be copied.

### Customisation

Open `animal-forest.css` and edit the `:root` block:

| Variable | What it controls |
| --- | --- |
| `--bg-color` | Paper background |
| `--primary-color` | Mint accent fills and the wavy rule |
| `--link-color` | Link and inline-code text |
| `--heading-color` | Heading brown |
| `--bold-stroke` | Extra weight for bold text (0 disables) |

---

## 📁 Repository Structure

```
animal-forest.css              entry file: palette + @import
animal-forest/
  animal-forest-base.css       all layout and component rules
  fonts/
    LXGWWenKai-Regular.ttf
    LXGWWenKai-Medium.ttf
    OFL.txt
screenshots/                   images used in this README and the theme gallery
README.md
LICENSE
```

---

## 🙏 Credits & License

- **Visual language**: inspired by the open-source [animal-island-ui](https://github.com/guokaigdg/animal-island-ui) by guokaigdg (MIT). Animal Forest is an independent theme and is not affiliated with or endorsed by that project.
- **Typeface**: [LXGW WenKai / 霞鹜文楷](https://github.com/lxgw/LxgwWenKai) by lxgw, licensed under the SIL Open Font License 1.1 (see `animal-forest/fonts/OFL.txt`).
- **All non-UI artwork** in the screenshots is original and generated for this theme.
- **Theme code**: MIT (see `LICENSE`).
