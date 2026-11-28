# Skills for LaTeX

A collection of focused agent skills for writing, editing, and troubleshooting LaTeX documents.

## Install

Add the skills to a project with:

```bash
npx skills add texfolia/skills
```

## Available skills

| Skill | What it helps with |
| --- | --- |
| [`beamer`](skills/beamer/SKILL.md) | Structuring and editing Beamer presentations, including frames, overlays, themes, and slide layout. |
| [`latex-accessibility`](skills/latex-accessibility/SKILL.md) | Improving document and PDF accessibility, including semantic structure, image descriptions, reading order, and validation. |
| [`latex-bibliography`](skills/latex-bibliography/SKILL.md) | Managing BibTeX/BibLaTeX entries, citation commands, and bibliography build issues. |
| [`latex-debugging`](skills/latex-debugging/SKILL.md) | Diagnosing LaTeX errors, warnings, references, package issues, and layout problems. |
| [`latex-figures`](skills/latex-figures/SKILL.md) | Including and arranging figures, captions, labels, subfigures, and image assets. |
| [`latex-glossaries`](skills/latex-glossaries/SKILL.md) | Managing glossary and acronym entries, printed lists, indexing workflows, and build issues. |
| [`latex-layout`](skills/latex-layout/SKILL.md) | Improving pagination, typography, page layout, spacing, and overflow in rendered documents. |
| [`latex-math`](skills/latex-math/SKILL.md) | Writing and debugging equations, mathematical notation, alignment, and references. |
| [`latex-tables`](skills/latex-tables/SKILL.md) | Creating readable tables with appropriate alignment, captions, units, and page layout. |
| [`latex-writing`](skills/latex-writing/SKILL.md) | Drafting and editing LaTeX prose while preserving technical meaning and source markup. |
| [`tikz`](skills/tikz/SKILL.md) | Creating and maintaining TikZ/PGF diagrams, styles, layouts, and labels. |

## Use

After installation, ask your coding agent for the LaTeX task you want help with. The agent can select a relevant skill from its description—for example, ask it to diagnose a compilation error or format an equation. In Zed, you can also open the slash-command menu and invoke a skill by name, such as `/latex-math` or `/tikz`.
