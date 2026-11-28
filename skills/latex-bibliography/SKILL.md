---
name: latex-bibliography
description: Manage citations and bibliography data in LaTeX projects. Use when editing BibTeX or BibLaTeX entries, citation commands, bibliography configuration, or citation-related build errors.
---

# LaTeX Bibliographies

Use this skill to update references and citation handling without disrupting the project's chosen bibliography system.

## Inspect before editing

- Determine whether the project uses BibTeX with `natbib`, BibLaTeX with Biber, or another established workflow. Check the preamble, bibliography files, build configuration, and nearby citation commands.
- Do not mix citation packages or change bibliography backends unless the user asks for that migration.
- Preserve existing citation keys and their spelling; keys may be used across multiple source files.

## Editing entries and citations

- Add or correct only bibliographic details supported by the provided source or project data. Never invent authors, titles, dates, page ranges, DOIs, or URLs. If a required fact cannot be verified, leave it out or ask for the source.
- Use the entry type and fields appropriate to the project's backend and existing style. Escape LaTeX-special characters in field values, and protect capitalization in titles only where it must remain unchanged in generated bibliography styles.
- Keep citation commands consistent with surrounding prose and the project's conventions. Do not remove a citation merely because it appears unused in a quick local search; check for indirect or generated references first.
- Avoid unrelated reformatting of bibliography files, as it makes review harder and can create noisy diffs.

## Validation

- Use the configured build process so the correct processor runs (for example, BibTeX or Biber). Rebuild enough times for citations and cross-references to settle.
- Check logs and output for undefined citation keys, duplicate keys, malformed entries, and unintended changes to bibliography style or ordering.
