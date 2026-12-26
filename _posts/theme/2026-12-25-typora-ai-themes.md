---
layout: theme
title: Typora AI Themes
category: theme
homepage: https://github.com/Summerwoodaaa/typora-ai-themes
download: https://github.com/Summerwoodaaa/typora-ai-themes/archive/refs/heads/main.zip
built-in: false
author: Summerwoodaaa
thumbnail: typora-ai-themes.png
typora-root-url: ../../
typora-copy-images-to: ../../media/theme/typora-ai-themes
---

Ten unofficial themes inspired by Claude, Codex, Kimi, Gemini and Apple, each in light and dark. Each family has its own code blocks, tables, quotes and alerts, with matching fonts for English and Chinese. They are not affiliated with any of these companies.

十个非官方主题，配色和排版借鉴 Claude、Codex、Kimi、Gemini 和 Apple，各有浅色、深色两版。

**Claude**

<a href="/media/theme/typora-ai-themes/claude.jpg"><img src="/media/theme/typora-ai-themes/claude.jpg" width="49%" style="display:inline" alt="Claude light"></a> <a href="/media/theme/typora-ai-themes/claude-dark.jpg"><img src="/media/theme/typora-ai-themes/claude-dark.jpg" width="49%" style="display:inline" alt="Claude dark"></a>

**Codex**

<a href="/media/theme/typora-ai-themes/codex.jpg"><img src="/media/theme/typora-ai-themes/codex.jpg" width="49%" style="display:inline" alt="Codex light"></a> <a href="/media/theme/typora-ai-themes/codex-dark.jpg"><img src="/media/theme/typora-ai-themes/codex-dark.jpg" width="49%" style="display:inline" alt="Codex dark"></a>

**Kimi**

<a href="/media/theme/typora-ai-themes/kimi.jpg"><img src="/media/theme/typora-ai-themes/kimi.jpg" width="49%" style="display:inline" alt="Kimi light"></a> <a href="/media/theme/typora-ai-themes/kimi-dark.jpg"><img src="/media/theme/typora-ai-themes/kimi-dark.jpg" width="49%" style="display:inline" alt="Kimi dark"></a>

**Gemini**

<a href="/media/theme/typora-ai-themes/gemini.jpg"><img src="/media/theme/typora-ai-themes/gemini.jpg" width="49%" style="display:inline" alt="Gemini light"></a> <a href="/media/theme/typora-ai-themes/gemini-dark.jpg"><img src="/media/theme/typora-ai-themes/gemini-dark.jpg" width="49%" style="display:inline" alt="Gemini dark"></a>

**Apple**

<a href="/media/theme/typora-ai-themes/apple.jpg"><img src="/media/theme/typora-ai-themes/apple.jpg" width="49%" style="display:inline" alt="Apple light"></a> <a href="/media/theme/typora-ai-themes/apple-dark.jpg"><img src="/media/theme/typora-ai-themes/apple-dark.jpg" width="49%" style="display:inline" alt="Apple dark"></a>

## Installation

These themes are put together by a small script, so copying CSS files from the download is not enough.

1. Download and unzip the file. You also need Python 3; macOS offers to install it when you run `python3` for the first time.
2. Open a terminal in the unzipped folder and run `python3 install.py`.
3. Restart Typora and pick a theme from the **Themes** menu.

The script also downloads open-source Chinese fonts (77 MB). To skip them, run `python3 install.py --skip-cjk-fonts`. If you already have a theme with the same file name, it is moved to a backup folder, not overwritten.

> Designed and tested on macOS with Typora 1.14.18. The script also supports Windows and Linux, but the themes have not been tested there, and Codex, Kimi and Apple use the system fonts of macOS.

## Credits

The themes are built on [typora_claude](https://github.com/blaxisomu/typora_claude) V19.6 by blaxisomu. That project has no license, so its code is not part of the download: the script fetches it from the original repository. Everything written for these themes is MIT licensed, and the bundled fonts are under the SIL Open Font License.

The homepage also has an optional floating panel for macOS. The themes work without it. It modifies Typora.app, so please read the notes there before installing it.
