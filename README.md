# High-Density Cheat Sheet Skill

Turn Word documents, PDFs, slides, or screenshots into **compact, readable LaTeX cheat sheets** using an AI agent.

## How to use

1. **Give your files to an AI agent.** Add this repository as a skill (or provide `SKILL.md` and `assets/template.tex`), then upload your Word document, PDF, slides, or images.
2. **Ask the AI to use the skill.** For example:

   > Use `exam-cheatsheet-latex` to convert these files into a dense, readable A4 cheat sheet. Keep all source content and formulas. Return an editable `.tex` file.

3. **Open the `.tex` file in [Overleaf](https://www.overleaf.com/).** Select **XeLaTeX** as the compiler, click **Recompile**, then download the PDF and print it. You can edit the LaTeX in Overleaf before printing.

The default layout is black and white, **A4, 3 columns, 6 pt**, with no page limit. The skill preserves the source instead of summarizing it.

[MIT License](LICENSE)
