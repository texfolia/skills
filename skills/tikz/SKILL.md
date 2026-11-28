---
name: tikz
description: Create and maintain diagrams with TikZ and PGF in LaTeX. Use for nodes, paths, reusable styles, diagram layout, TikZ libraries, and TikZ compilation or rendering issues.
---

# TikZ Diagrams

Use this skill when creating or editing diagrams written with TikZ/PGF.

## Inspect the document setup

- Check the existing TikZ packages, libraries, styles, compiler, and diagram examples before adding commands. Reuse established naming and visual conventions.
- Load only libraries required by the diagram and do so in the appropriate shared preamble or local configuration. Do not change the compiler or add externalization unless the project already supports it or the user requests it.
- Choose TikZ for diagrams that benefit from native LaTeX labels and precise vector layout. Use existing image assets or plotting tools instead when they are a better fit for complex illustrations or data-heavy plots.

## Build maintainable diagrams

- Use meaningful node names and reusable styles when repeated elements share formatting. Keep coordinates and paths understandable so future edits are straightforward.
- Make node text concise and legible at the final document size. Use consistent spacing, alignment, line weights, and arrow styles; avoid unnecessary decoration.
- Prefer relative positioning or named anchors when they make layout easier to maintain. Avoid unnecessary absolute coordinates for simple diagrams.
- Keep math and text correctly grouped in nodes, and escape special characters where required. Preserve the diagram's logical relationships and directionality.
- Scope styles and transformations to the intended diagram or element so they do not leak into surrounding content.

## Validate

- Compile using the project's configured engine and inspect the rendered diagram at its final size.
- Check for missing TikZ libraries, undefined styles or coordinates, clipped nodes, label collisions, and overly small text. Successful compilation does not guarantee a readable layout.
