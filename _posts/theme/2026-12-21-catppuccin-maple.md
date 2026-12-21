---
layout: theme
title: Catppuccin Maple
category: theme
homepage: https://github.com/ibreez3/typora-catppuccin-maple
download: https://github.com/ibreez3/typora-catppuccin-maple/releases/latest/download/typora-catppuccin-maple-v1.0.0.zip
built-in: false
author: ibreez3
author_url: https://github.com/ibreez3
thumbnail: catppuccin-maple.png
description: A Typora theme suite featuring all four official Catppuccin flavors (Latte, Frappé, Macchiato, Mocha), tuned for Maple Mono with contextual ligatures, cursive italics, and CJK typography.
tags: [light, dark, catppuccin, monospace, cjk, code]
typora-root-url: ../../
typora-copy-images-to: ../../media/theme/catppuccin-maple
---

# Catppuccin Maple

A Typora theme suite implementing all four official [Catppuccin](https://github.com/catppuccin/catppuccin) flavors (**Latte**, **Frappé**, **Macchiato**, and **Mocha**), tuned for **Maple Mono** with contextual ligatures, cursive italics, and balanced English/CJK reading rhythm.

![Catppuccin Maple four-flavor overview](/media/theme/catppuccin-maple/preview.png)

## Highlights

- **4 official flavors** in one drop-in package sharing `catppuccin/base.css`:
  - `Catppuccin Latte` (light)
  - `Catppuccin Frappe` (dark)
  - `Catppuccin Macchiato` (dark)
  - `Catppuccin Mocha` (dark)
- **Full palette coverage**: Catppuccin rainbow headings (`h1`–`h6`), CodeMirror & source-mode syntax highlighting, GitHub alerts, Mermaid diagrams, tables, sidebar, quick-open panel, search bar, modals, and scrollbars.
- **Easy accent customization**: change `--ctp-accent` in `catppuccin/base.css` (defaults to `var(--ctp-mauve)`).
- **Lightweight package**: fonts are not bundled; install [Maple Mono NF CN](https://github.com/subframe7536/maple-font/releases) for the intended look, or rely on built-in macOS / Windows / Linux fallbacks.
- **Print-ready**: includes `@media print` pagination rules.

## Installation

1. Download the release archive (`typora-catppuccin-maple-v1.0.0.zip`) and extract `catppuccin/` and the four `catppuccin-*.css` files directly into Typora's `themes` folder.
2. Restart Typora and choose a flavor from the **Themes** menu.

## Platform Note

Designed and tested on macOS (Typora 1.14); uses standard Typora CSS variables and cross-platform font fallbacks for Windows/Linux.
