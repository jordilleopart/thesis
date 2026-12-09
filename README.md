# Radar: Design and Development of an iOS App

This repository contains the LaTeX source for **Radar**, the bachelor's thesis of Jordi Lleopart Sanglas, submitted to the Department of Engineering in July 2026.

Radar is an iOS application for discovering what music people nearby are listening to in real time. The application combines GPS presence, Spotify integration, SwiftUI, SwiftData, and Supabase to connect users with shared musical interests in physical space.

A compiled copy of the thesis is available at [`MIT-Thesis.pdf`](MIT-Thesis.pdf).

## Main source

The thesis is written in [`MIT-thesis-template/MIT-Thesis.tex`](MIT-thesis-template/MIT-Thesis.tex). Chapter and appendix content is split across the `.tex` files in the same directory.

- `chapter1.tex` through `chapter7.tex` contain the main chapters.
- `appendixa.tex` through `appendixi.tex` contain the appendices.
- `abstract.tex` contains the abstract.
- `acknowledgments.tex` contains the acknowledgments.
- `thesis-ref.bib` contains the bibliography.
- `figures/` contains the images and diagrams used by the thesis.
- `fontsets/` contains the available font configurations.
- `mydesign.tex` contains document design customizations.

## Requirements

Use a current LaTeX distribution with:

- TeX Live 2022 or later
- `latexmk`
- LuaLaTeX or pdfLaTeX
- Biber
- A font capable of typesetting the selected thesis font set

LuaLaTeX is recommended because it supports the Unicode font configurations and is the engine used for the tagged-PDF setup in the template.

## Building

From the repository root, build the thesis with:

```bash
cd MIT-thesis-template
latexmk -lualatex -interaction=nonstopmode MIT-Thesis.tex
```

The generated PDF is created as `MIT-Thesis.pdf` in `MIT-thesis-template/`.

To remove generated auxiliary files:

```bash
latexmk -C
```

## Editing

Start with [`MIT-Thesis.tex`](MIT-thesis-template/MIT-Thesis.tex) to update document metadata and the title, author, degree, supervisor, readers, and submission date.

The main document compiles files in this order:

1. Table of contents and lists
2. Chapters 1-7
3. Appendices A-I
4. Bibliography

To add or remove a chapter or appendix, update the matching `\include{...}` entry in `MIT-Thesis.tex`.

## PDF accessibility

The document enables tagged-PDF metadata and sets the PDF version and standard in `MIT-Thesis.tex`. Tagged output requires a recent LaTeX release and LuaLaTeX. The repository's CSS file, `mitthesis-style.css`, supports HTML appearance when tagged PDF is used.

## Thesis template

The repository uses the `mitthesis` LaTeX class and documentation. The template was originally created and is maintained by John H. Lienhard V.

- [`mitthesis.cls`](mitthesis.cls): thesis document class
- [`mitthesis-doc/mitthesis-doc.pdf`](mitthesis-doc/mitthesis-doc.pdf): template documentation
- [MIT thesis specifications](https://libraries.mit.edu/distinctive-collections/thesis-specs/)
- [mitthesis package on CTAN](https://ctan.org/pkg/mitthesis)

## License

Copyright (c) 2026 John H. Lienhard.

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
