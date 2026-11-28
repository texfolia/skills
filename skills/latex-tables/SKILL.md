---
name: latex-tables
description: Create, edit, and troubleshoot tables in LaTeX. Use for tabular alignment, headers, captions, labels, long tables, numeric columns, and table overflow or readability issues.
---

# LaTeX Tables

Use this skill to make tables clear, robust, and consistent with the document's existing LaTeX setup.

## Inspect and preserve conventions

- Check the document class, loaded table packages, compiler, and nearby examples before choosing an environment.
- Prefer the project's established tools (for example, `booktabs`, `tabularx`, `longtable`, or `siunitx` if already configured). Do not add overlapping packages or change global table styling for a one-table edit without need.
- Preserve data values and units exactly. Do not infer missing values or silently reorder rows or columns.

## Table structure

- Use clear, concise column headers and align each column according to its content. Use consistent units and precision; use a configured numeric-column tool when appropriate.
- Keep tables readable at the target page or column width. Adjust column definitions, line breaks, or table structure before reducing font size or scaling the entire table.
- Use `booktabs` rules when the project supports them; avoid excessive horizontal rules and vertical rules unless required by an established style.
- Add a concise caption and stable label following local conventions, and ensure the surrounding text references the table appropriately.
- Use a multipage table environment only when the table genuinely needs to span pages and the document class supports it.

## Validation

- Compile the document and check for alignment errors, overfull boxes, unresolved references, and tables that float far from their discussion.
- Inspect the output at normal reading size to verify headers, rules, and numeric alignment remain legible.
