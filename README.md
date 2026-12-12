# CubeAI · A single-column LaTeX template

[![License: MIT](https://img.shields.io/badge/License-MIT-275681)](LICENSE)
[![Compiler: pdfLaTeX](https://img.shields.io/badge/Compiler-pdfLaTeX-275681)](#local-compilation)

A single-column research preprint template by [Cheng Chen](https://alexchenc10.tech/). CubeAI pairs Computer Modern with a compact author block, left-aligned pseudocode, and figures or tables placed alongside the paragraphs that explain them.

[**Interactive preview**](https://alexchenc10.tech/cubeai/) · **[Download the Overleaf ZIP](https://raw.githubusercontent.com/ceasonen/cube_style/main/cubeai-template.zip)** · **[Read the example PDF](cubeai-example.pdf)** · [Star on GitHub](https://github.com/ceasonen/cube_style)

## See the template in use

<a href="cubeai-example.pdf#page=1"><img src="docs/previews/first-page.webp" width="360" alt="Example first page with the CubeAI logo, author affiliations, a tinted abstract, and a full-width results table"></a>
<a href="cubeai-example.pdf#page=2"><img src="docs/previews/algorithm-and-results.webp" width="360" alt="Example methods and results page with an equation, left-aligned pseudocode, and references"></a>

- **[First page](cubeai-example.pdf#page=1)** — Place your lab or university logos above the title, then set affiliations and author notes.
- **[Methods and results](cubeai-example.pdf#page=2)** — Keep equations, pseudocode, and references within the same column.
- **[Appendix](docs/previews/appendix.webp)** — See the compact appendix with a diagram and table beside the text.

Author names, addresses, and results in the example are placeholders.

## Quick start

1. In Overleaf, choose **New Project → Upload Project** and select the template ZIP.
2. Set the main document to `main.tex` and choose **pdfLaTeX** as the compiler.
3. Edit the manuscript in `main.tex` and add references to `references.bib`. The layout is defined in `cubeai.sty`.

## First page

- Set the title with `\title`. Use `\CubeTitleBreak` to add a line break at the same Computer Modern font size.
- Use `\CubeAuthor` and `\CubeAffiliation` to link authors and institutions. You can assign multiple affiliation numbers to one author. Institution abbreviations appear in bold black sans serif.
- Set equal-contribution and corresponding-author notes with `\CubeContact`. They appear in the first-page footer.
- Place the abstract in the `abstract` environment.

Put the logo files in a `logos/` directory and replace the sample cube with the following commands. The marks and header rule appear on the first page.

```latex
\CubeHeaderMarks{%
  \CubeHeaderLogo{logos/university-a.pdf}\hspace{11pt}%
  \CubeHeaderLogo[20pt]{logos/university-b.pdf}%
}
```

## Algorithms, figures, and tables

- Wrap pseudocode in an `algorithm` environment and apply the `cubeai-pseudocode` style to `lstlisting`. The title, note, and every line of pseudocode share the same left edge. Use `end for` to mark the end of a loop.
- Use standard `figure` and `table` environments for full-width content. For narrower content, use `\CubeInlineEvidence[.51]{Text}{Figure or table}` to place it beside the discussion. The optional argument sets the right-hand block to 51% of the line width. Use `\captionof{figure}{…}` or `\captionof{table}{…}` to number inline evidence.
- Call `\CubeAppendixLayout` after `\appendix` for tighter appendix spacing.

## Local compilation

With TeX Live or MacTeX installed, run these commands from the template directory.

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```
