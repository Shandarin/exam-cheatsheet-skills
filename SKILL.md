---
name: exam-cheatsheet-latex
description: Turn user-provided Word, PDF, slides, or images into dense, readable, source-faithful, editable LaTeX cheat sheets for Overleaf and printing. Use when the user wants a compact exam reference with formulas, proofs, pseudocode, or mixed Chinese/English content.
---

# High-Density, Readable LaTeX Cheat Sheets

## Goal

Convert the user-selected source files into an editable `.tex` cheat sheet that can be compiled with **XeLaTeX** in Overleaf and printed as a PDF. Optimize information density **without sacrificing readability or changing source content**. This skill is for transcription and layout, not for summarizing, correcting, or teaching the material.

## Non-negotiable source rules

1. Read **all** source pages and inspect embedded screenshots, equations, tables, and pseudocode; extracted text alone can miss most of a document.
2. Preserve original wording, language, mathematical statements, order, proof steps, equations, algorithms, and headings. Do not silently shorten, deduplicate, invent, fix, or supplement the source. Only apply these transformations when the user expressly asks.
3. Convert meaningful text, screenshots of equations, and pseudocode to **editable LaTeX**, not pasted images. For visual-only diagrams that cannot be represented faithfully as text, report the missing information separately; do not pretend the content was preserved.
4. For a new full conversion, use only the latest supplied file unless the user explicitly asks to merge previous versions. For an incremental update, append or replace only the content requested.
5. If the source contains an error or is unreadable, keep the original when possible and flag the issue separately. Mathematical verification and correction are separate, explicitly requested tasks.

## Layout defaults

| Setting | Default |
|---|---|
| Paper | A4 portrait |
| Columns | **3**, automatic flow |
| Page count | **No limit**: never omit content to fit a page target |
| Body text / baseline | **6 pt / 6.0 pt** |
| Margins | **4 mm** (increase if required by printer) |
| Column gap | ~2.5 mm |
| English font | TeX Gyre Termes |
| Chinese font | XeLaTeX-compatible CJK serif, e.g. FandolSong-Regular |
| Color and images | Black text on white; **no images** in final sheet |
| Paragraph and list spacing | Zero or minimal |
| Display equation spacing | All four display skips **0 pt**; `\jot=0pt` |
| Compiler | **XeLaTeX** |

Use `assets/template.tex` as the starting point. Keep the result editable, not flattened to an image. Readability and correctness outrank saving one line of space.

## Sections and mathematical notation

- Number **main knowledge chapters**, use bold headings and a thin full-column rule below each heading. Keep subheadings smaller and visually distinct. Keep a heading and its rule together; avoid orphan headings at column bottoms.
- Prefer **inline** `\(...\)` for short, ordinary formulas, including formulas after “Thus:”, “Therefore:”, “Complexity:”, or a similar short prefix. Do not put the label and short formula on separate lines when they fit together.
- Keep `\[...\]`, `aligned`, `cases`, matrices, and long recurrence derivations when their structure requires multiple lines. Preserve displayed derivation alignment, but remove excessive space above, below, and between lines.
- Apply zero display skips **after selecting the 6 pt font**, including at document start; ensure subsequent style or font changes do not reintroduce large gaps.
- In a dense **formula summary**, separate adjacent short formulas with a clearly visible but compact separator such as `\formulasep` (`|` with a little horizontal space). Do not put every formula on a separate line, and do not confuse the separator with mathematical operators.
- Keep source boxes/notation when helpful. Do not scale long expressions to illegible sizes to force them onto one line; break them at meaningful operators instead.
- Preserve equation symbols, exponents, subscripts, inequality directions, indices, brackets, and units precisely.

## Text and algorithms

- Keep proof order, algorithms, pseudo-code indentation, definitions, notes, and examples in source order.
- Convert algorithm screenshots to compact, selectable text, with math tokens in LaTeX as needed.
- Avoid large heading gaps, default list indentation, excessive line breaks, screenshots, decorative titles, or forced page breaks.
- Use a clear monochrome hierarchy, with compact spacing between paragraphs and sections.

## Workflow

1. Identify precisely which source(s) to convert or which previous cheat sheet to update.
2. Inspect DOCX/PDF content **and images**; transcribe all meaning-bearing material, including formulas missing from parsed text.
3. Create or update the complete LaTeX source, using the defaults above unless the user provides overrides.
4. Compile with XeLaTeX when tools are available. Fix invalid LaTeX, font/glyph issues, overfull columns, inconsistent section formatting, and excessive equation spacing.
5. Visually inspect **every generated page**, ensuring no clipping, dropped symbols, accidental duplicates, or unreadable formulas.
6. Deliver the **editable `.tex`** and, when compiled, a PDF. If compiling or inspecting is not possible, say so instead of claiming successful validation. For Overleaf, tell the user to select the **XeLaTeX** compiler.

## Priority

1. Complete, faithful content
2. Clear readable math and text
3. Compact A4 three-column layout
4. Small whitespace and efficient pages, **without a fixed page limit**
