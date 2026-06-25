# SUSTech Beamer Theme & Slide Template

A reusable **Beamer** theme for academic paper-sharing talks, built **on top of the
standard Madrid theme** and recolored with a low-saturation academic palette. Ships
with a ready-to-fill slide template, a bundled title-page logo, and a `latexmkrc` so it
works with **zero system installation**.

> Author: **Haobo Yang** · [github.com/yhbcode000](https://github.com/yhbcode000) · yhbcode000@foxmail.com
> Chinese (CJK) decks are supported via `ctexbeamer` + **XeLaTeX**.

---

## Preview

See [`main_template.pdf`](main_template.pdf) for the rendered template (all sections,
placeholders, and every theme feature).

---

## Repository layout

```
.
├── main_template.tex                     # content-free starter — copy to main.tex
├── main_template.pdf                     # rendered preview
├── latexmkrc                             # adds ./sustech-theme// to TEXINPUTS
├── .gitignore
└── sustech-theme/
    ├── beamerthemesustech.sty            # master: Madrid + color + elements + logo
    ├── beamercolorthemesustech.sty       # academic color palette
    ├── beamerthemesustech-elements.sty   # macros, callout, tables, section dividers
    └── assets/
        └── sustech_logo.png              # title-page logo
```

---

## Quick start

1. Copy `main_template.tex` to `main.tex` and replace every `〈…〉` placeholder.
2. Put your figures in a `figures/` folder and swap each `\phfig` for `\fitfigure{your_image}`.
3. Build with XeLaTeX (the `latexmkrc` puts the theme on `TEXINPUTS`):

```bash
latexmk -xelatex main.tex
```

Minimal preamble:

```latex
\documentclass[aspectratio=169,10pt]{ctexbeamer}
\usetheme{sustech}
\title[短标题]{中文主标题}
\subtitle{English subtitle}
\author[汇报人]{汇报人姓名}
\institute[机构]{机构 · 会议/期刊}
\date{YYYY-MM-DD · 地点}
\begin{document}
% ... frames ...
\end{document}
```

Reusing elsewhere: copy `sustech-theme/` **and** `latexmkrc` next to your `main.tex`,
then `\usetheme{sustech}`.

---

## Color scheme

| Role | Color | Hex | Used for |
|------|-------|-----|----------|
| Primary (deep) | deep teal-blue | `#2C5F7C` | frame titles, section titles, table header, title page |
| Primary (std) | academic blue | `#3A6F8C` | block titles, footline mid |
| Primary (soft) | soft blue | `#5B8FA8` | footline tertiary, auxiliary |
| Accent | academic orange | `#E67E22` | keywords, emphasis, numbering, bullets, callout titles |
| Accent 2 | soft gold | `#F4B942` | `\hlbox` inline highlight |
| Support | grey-green | `#7C9A92` | example-block titles |
| Support | light grey | `#EAECEF` | alt table rows, cards |
| Support | soft grey | `#F5F7F8` | block bodies |
| Background | white | `#FFFFFF` | page |
| Body text | dark grey | `#323236` | normal text |

---

## Macros & environments

| Command | Purpose |
|---------|---------|
| `\shl{...}` | emphasis (orange bold) |
| `\keyword{...}` | keyword (orange bold) |
| `\brandemph{...}` | emphasis (orange italic) |
| `\hlbox{...}` | gold inline highlight (key numbers) |
| `\metric{num}{label}` | big number + caption (stat row) |
| `\fitfigure{file}` | overflow-safe figure (width + max height) |
| `\figcap{n}{text}` | caption “图 n: text” (prefix won't line-break) |
| `\begin{callout}[title] ... \end{callout}` | takeaway box (orange alertblock) |
| `\theadrow` / `\altrow` / `\thc{...}` | table header row / alt row / header cell |
| `\zonetext` `\zonefig` `\zonehalf` | column widths (0.55 / 0.42 / 0.48) |
| `\tightgap` / `\deckgap` | consistent vertical gaps |

### Section dividers with a one-line summary

Each `\section` auto-generates a divider (Part N + title + rule). Add a one-line summary
of the paper for that section by setting `\secblurb` **before** the `\section`:

```latex
\renewcommand{\secblurb}{这一节用一句话概括本文在该部分的核心思想。}
\section{方法}
```

### Figure-caption prefix

Defaults to `图`; change globally with `\setfigureprefix{Figure}`.

---

## Customization

```latex
% Title-page logo (bundled default = SUSTech). Override per deck:
\renewcommand{\sustechlogo}{my_logo}      % file under figures/ or theme assets/

% Author credit macros (defined, not auto-rendered — place them where you like):
\setcreditauthor{Your Name}
\setcreditgithub{github.com/you}
\setcreditemail{you@example.com}
```

---

## Requirements

- **XeLaTeX** (for CJK via `ctexbeamer`); `latexmk` recommended.
- TeX Live / MiKTeX with `beamer`, `ctex`, `booktabs`, `colortbl`, `graphicx`, `amsmath`.
- No system install of the theme needed — `latexmkrc` handles the path.

---

## License / credit

Free to use and modify. Please keep the authorship credit in the `.sty` headers.
Theme by **Haobo Yang**.
