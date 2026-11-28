---
name: latex-math
description: Write, edit, and debug mathematical notation in LaTeX. Use for equations, alignment, symbols, theorem notation, and math-mode or cross-reference issues.
---

# LaTeX Mathematics

Use this skill for mathematical content in LaTeX while preserving the author's definitions and meaning.

## Preserve semantics

- Read the surrounding text and notation before editing. Keep symbols, assumptions, variable domains, and equation meaning consistent; ask if the intended mathematics is ambiguous rather than guessing.
- Reuse established macros and notation. Avoid adding global shortcuts for one-off symbols or redefining standard commands without a clear project-wide reason.
- Distinguish inline mathematics from displayed equations based on readability and the surrounding prose.

## LaTeX conventions

- Prefer standard math environments from the project's existing packages. Use `align` or related `amsmath` environments for multi-line equations, and align at meaningful relations rather than spacing by hand.
- Use `\(...\)` for inline mathematics and `\[...\]` or a numbered environment for display mathematics; avoid legacy `$...$` and `$$...$$` delimiters in new source unless the project explicitly follows that convention.
- Use semantic commands such as `\operatorname{...}` for named operators and `\text{...}` for text within equations. Use `\label` and `\eqref` consistently with the document's existing numbering and reference style.
- Break long equations at mathematically natural points. Do not force fit with arbitrary spacing, tiny fonts, or unexplained scaling.

## Validation

- Compile the affected document and check for math-mode errors, undefined commands, overfull equations, and unresolved references.
- Review the rendered equation for alignment, delimiter sizing, and readability; compilation success does not guarantee good mathematical typography.
