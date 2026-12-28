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
description: 一款暖色羊皮纸底、薄荷茶点缀、内置霞鹜文楷手写字体的浅色 Typora 主题——标题各有声线，列表带引导线，表格像米纸卡片，侧栏安静舒适。
tags: [light, paper, wenkai, handwriting, cjk, animal-island-ui]
built-in: false
typora-root-url: ../../
typora-copy-images-to: ../../media/theme/animal-forest
---

# Animal Forest

> 一款暖色羊皮纸底、薄荷茶点缀、内置 **霞鹜文楷（LXGW WenKai）** 手写字体的浅色 Typora 主题。

[⭐ GitHub 仓库](https://github.com/ZhengYu33/typora-theme-animal-forest) ｜ [⬇️ 下载主题（ZIP）](https://github.com/ZhengYu33/typora-theme-animal-forest/archive/refs/heads/main.zip)

---

## 视觉展示

![Animal Forest——标题与行内样式](/media/theme/animal-forest/hero.png)

### 海边的安静书桌

Animal Forest 由三种安静的材料构成：**奶油羊皮纸**、**薄荷茶** 和 **一支好笔**。正文是暖棕色（`#725d42`），落在 `#f8f8f0` 的纸面上，底下有若隐若现的波点墙纸；链接与行内代码沉入深青色（`#0b7d73`），对比度保持在 4.5:1 以上。

- **标题**各有自己的声线——H1 居中并带一条金色短横线，H2 配薄荷圆点，H3 是青色胶囊，H4 是暖沙标签，H5 是更柔和的棕色，H6 是一枚空心小圆点。
- **行内样式**覆盖链接、加粗（同色细描边，让文楷 Medium 字重也能读出「粗」）、斜体、`行内代码` 胶囊、==高亮==、`kbd` 按键、删除线、下划线与脚注。

---

### 各归其位的列表

![有序、无序与任务列表及引导线](/media/theme/animal-forest/lists.png)

- 有序列表三级依次计数 **1. → a. → i.**，每一层嵌套都有细竖线相连。
- 无序列表用薄荷圆点，并共用同样的引导线，层级再深也不会跑偏。
- 任务列表渲染为打了勾的纸面复选框。

---

### 引用、提示与折叠

![引用块、五种提示色与折叠块](/media/theme/animal-forest/blocks.png)

- 引用块是**薄荷纸卡片**，带柔和圆点与圆角；嵌套引用退回素纸，改用虚线边框。
- **五种提示类型**（note、tip、important、warning、caution）各自拥有填充色、边框色与标签色。
- `<details>` 折叠块展开后是白纸，标题条为暖沙色。

---

### 表格与代码

![圆角米纸表格与浓缩咖啡色代码块](/media/theme/animal-forest/tables-code.png)

- 表格置于圆角米纸卡片（`#f7f3df`）中，内边距 6px，行线为虚线，斑马纹柔和，悬停时浮出一枚暖沙胶囊。
- 代码块是深浓缩咖啡色面板，不加重投影；注释与行号依然清晰，`tab-size` 为 4。

---

### 图片、分隔线与脚注

![带浅色相框的独立图片、波浪分隔线与脚注](/media/theme/animal-forest/images-rules.png)

- 只有独立成段的图片才会套上浅色纸相框（10px 衬板、12px 圆角、柔和投影）；行内徽章与图标不受影响。
- 分隔线用 alpha 蒙版绘制，波浪颜色跟随 `--primary-color`。
- 脚注引用是薄荷胶囊；分隔线与脚注保留各自更安静的样式。

---

### 侧边栏

![主题侧边栏中的大纲与文件列表](/media/theme/animal-forest/sidebar.png)

- 大纲条目之间以引导线相连，每一级过长时都会以省略号截断。
- 当前大纲行与当前文件都用深墨青填充、白字显示，「我在哪儿」一眼可见。
- 文件搜索框、文件列表、日期与文件夹路径都已换成暖色调。

---

## ✨ 特性

- 🎨 **纸感与薄荷配色**——`animal-forest.css` 顶部的一个 `:root` 块收纳全部颜色，改一个变量，整个主题跟随变化。
- ✍️ **内置霞鹜文楷（Regular + Medium）**，附 SIL OFL 1.1 许可；若系统已全局安装文楷，会优先使用系统里的那一份。
- 🀄 **中文优先的排版**——中英文共用一款手写字体，字号与行高为长文阅读仔细设定。
- 📑 **完整的 Markdown 覆盖**——H1–H6 标题、列表、任务列表、引用、提示块、表格、代码块、行内代码、图片、分隔线、脚注、目录、`<details>`、YAML 头信息。
- 🧭 **侧边栏美化**——大纲、文件、搜索与悬停态沿用同一套配色。
- 🖨️ **打印友好**——独立的打印样式表避免表格与代码块尴尬截断。
- 📱 **窄窗适配**——窗口小于 920px 与 720px 时，内边距与缩进逐级收缩。

---

## 📦 安装

1. 下载主题压缩包 **[main.zip](https://github.com/ZhengYu33/typora-theme-animal-forest/archive/refs/heads/main.zip)**（或 clone 仓库）。
2. 在 Typora 中打开主题文件夹：
   - **Windows / Linux**：`文件 → 偏好设置 → 外观 → 打开主题文件夹`
   - **macOS**：`Typora → 设置 → 外观 → 打开主题文件夹`
3. 把以下两项并排复制进该文件夹：
   - `animal-forest.css`
   - `animal-forest/`（包含基础样式表与两个字体文件）
4. 重启 Typora，在 `主题` 菜单中选择 **Animal Forest**。

> 压缩包里的 `README.md`、`LICENSE` 与 `screenshots/` 仅为说明文档，无需复制。

### 自定义

打开 `animal-forest.css`，编辑 `:root` 块：

| 变量 | 控制的内容 |
| --- | --- |
| `--bg-color` | 纸张底色 |
| `--primary-color` | 薄荷色填充与波浪分隔线 |
| `--link-color` | 链接与行内代码文字 |
| `--heading-color` | 标题棕色 |
| `--bold-stroke` | 加粗的额外字重（`0` 可关闭） |

---

## 📁 仓库结构

```
animal-forest.css              入口文件：调色板 + @import
animal-forest/
  animal-forest-base.css       全部布局与组件规则
  fonts/
    LXGWWenKai-Regular.ttf
    LXGWWenKai-Medium.ttf
    OFL.txt
screenshots/                   本说明与主题画廊中使用的展示图
README.md
LICENSE
```

---

## 🙏 致谢与许可

Animal Forest 站在两个优秀的开源项目之上，没有它们就没有这个主题，特此致谢：

- **视觉语言**：感谢 guokaigdg 开源的 [animal-island-ui](https://github.com/guokaigdg/animal-island-ui)（MIT 许可）。本主题的配色、圆角、点阵、胶囊标签与卡片质感都从它的组件和设计语言中获得启发。Animal Forest 是独立作品，与该项目的原作者无从属、合作或背书关系。
- **字体**：感谢 lxgw 开源的 [霞鹜文楷 / LXGW WenKai](https://github.com/lxgw/LxgwWenKai)，采用 SIL Open Font License 1.1 许可（随主题附带 `animal-forest/fonts/OFL.txt`）。没有这款字体，就没有这个主题的手写气质。
- 截图中的全部非 UI 素材均为本主题原创绘制，未使用任何有版权的素材。
- **主题代码**：MIT（见 `LICENSE`）。
