# CubeAI Single-Column LaTeX Template

[Download the template ZIP](cubeai-template.zip) · [View the example PDF](cubeai-example.pdf)

CubeAI is a single-column template for research preprints. The example shows a first-page header with institutional logos, a left-aligned algorithm, and figures and tables set alongside the text that discusses them. Author names, addresses, and results in the example are placeholders.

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
