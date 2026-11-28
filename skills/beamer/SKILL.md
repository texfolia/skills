---
name: beamer
description: Create, edit, and troubleshoot LaTeX Beamer presentations. Use for slide structure, frames, overlays, themes, speaker notes, and presentation-specific compilation or layout issues.
---

# Beamer Presentations

Use this skill when working on a LaTeX presentation built with Beamer.

## Workflow

- Inspect the document class, theme, preamble, and nearby frames before editing. Preserve the project's visual style, macros, and package choices rather than introducing a new theme or framework.
- Follow the repository's documented build command and compiler. If none is documented, inspect the source and available build files before choosing a command.
- Keep edits focused on the requested content or issue. Preserve the author's technical meaning, citations, labels, and frame references.

## Slide design and source

- Give each frame a clear purpose and a concise title. Organize material into a meaningful sequence; avoid turning prose paragraphs into dense slides.
- Prefer one main idea per frame, readable text, and diagrams or examples when they clarify the material. Avoid shrinking text simply to force excessive content onto a slide.
- Use overlays only when progressive disclosure helps the audience. Keep overlay behavior predictable and avoid needless `\pause` or overlay specifications.
- Use existing Beamer structures such as `block`, `alertblock`, and columns when they fit the deck's established style. Keep column contents balanced and check that the layout remains usable at presentation size.
- Mark frames containing verbatim content or other fragile material with Beamer's `fragile` option when required. Do not add it indiscriminately.
- Keep notes, citations, and handout behavior consistent with the project's existing setup.

## Validation

- Compile the presentation using its configured toolchain when available. Check the log for errors and warnings, especially undefined references, missing graphics, and overfull boxes.
- Review the affected slides in the generated output when possible; successful compilation alone does not guarantee that overlays or layout look right.
