# CubeAI 单栏论文模板

[下载模板 ZIP](cubeai-template.zip) · [查看示例 PDF](cubeai-example.pdf)

`main.tex` 是可直接编辑的示例，`cubeai.sty` 定义版式，`references.bib` 提供示例引文。题名各行使用同一字号的 Computer Modern，学校简称使用黑色粗体无衬线。示例中的署名、邮箱和数据均为占位内容。

## 更换首页信息

- 用 `\title` 设置题名。用 `\CubeTitleBreak` 换行时，两行字号一致。
- 用 `\CubeHeaderMarks` 放入学校 Logo。标识和横线只显示在首页，题名、作者和单位排在线下。
- 用 `\CubeAuthor` 和 `\CubeAffiliation` 绑定作者及单位。用 `\CubeContact` 填写首页页脚的共同一作和通讯说明。
- 摘要写在 `abstract` 环境。算法使用 `algorithm` 环境，代码使用 `lstlisting` 的 `cubeai-pseudocode` 样式。

例如，将示例里的魔方改为学校 Logo：

```latex
\CubeHeaderMarks{%
  \CubeHeaderLogo{logos/university-a.pdf}\hspace{11pt}%
  \CubeHeaderLogo[20pt]{logos/university-b.pdf}%
}
```

## 附录和编译

在 `\appendix` 后调用 `\CubeAppendixLayout` 收紧附录间距。普通宽图用 `figure`，宽表用 `table`。`\CubeInlineEvidence[.51]{正文}{图或表}` 将较窄的证据和正文并排，`.51` 是右侧占栏宽的比例。并排图表用 `\captionof{figure}{…}` 或 `\captionof{table}{…}` 编号。

将 ZIP 上传到 Overleaf，选择 `main.tex` 和 pdfLaTeX。本地可用 TeX Live 或 MacTeX。

```sh
pdflatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
pdflatex -interaction=nonstopmode -halt-on-error main.tex
pdflatex -interaction=nonstopmode -halt-on-error main.tex
```
