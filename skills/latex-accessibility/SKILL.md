---
name: latex-accessibility
description: Improve the accessibility of LaTeX documents and their generated PDFs. Use for semantic structure, tagged-PDF workflows, image descriptions, reading order, link text, accessible tables and math, or accessibility checks against a target standard.
---

# LaTeX Accessibility

Use this skill when authoring or reviewing a LaTeX source document or its generated PDF for accessibility. PDF accessibility depends on the LaTeX distribution, engine, class, packages, and tagging support; do not promise conformance based on source changes or a single automated check.

## Establish the target and toolchain

- Ask which output must be accessible (PDF, HTML, or both) and whether a required standard, institution, publisher, or evaluation tool applies.
- Inspect the document class, compiler, LaTeX distribution, package stack, and build configuration. Check current documentation for supported tagging and metadata interfaces before changing the preamble.
- Preserve required templates and existing content. Do not insert setup commands copied from an unrelated or outdated workflow; verify that the active toolchain supports them.

## Improve source and structure

- Use semantic sectioning and native LaTeX structures in a logical reading order. Keep heading levels meaningful; do not simulate headings with visual formatting alone.
- Provide accurate, concise text alternatives for informative images using the interface supported by the project's toolchain. Mark decorative imagery as decorative where supported. Do not put essential information only in an image or color treatment.
- Write descriptive link text that makes sense out of context. Ensure color is not the sole way information or status is conveyed, and maintain sufficient contrast in the rendered output.
- Structure tables with clear headers and simple relationships where possible. Avoid relying on visual position alone to communicate which header applies to a cell.
- Preserve mathematical meaning and symbols. When the target format or readership requires it, provide an accessible textual explanation or alternative representation using a workflow supported by the project.
- Set document language and useful title metadata through the supported mechanism, and check that generated text remains searchable and selectable where expected.

## Check the generated output

- Build with the project's documented command and inspect the PDF, not just the TeX source. Check reading order, text extraction, headings, links, image alternatives, tables, language, and metadata as applicable to the target.
- Use an appropriate PDF accessibility validator when available, then manually review issues it cannot reliably judge, such as whether alternative text conveys the image's purpose.
- If assistive technology is available, test representative content with it. Treat automated results as evidence, not proof of full conformance.
- Report toolchain limitations and unresolved barriers clearly. Do not claim PDF/UA or other standards conformance unless the complete output has been evaluated against that standard.
