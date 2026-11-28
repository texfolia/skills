---
name: latex-glossaries
description: Create and maintain LaTeX glossaries, acronym lists, and indexes. Use for entry definitions, first-use behavior, printing glossaries, cross-references, or glossary build and sorting problems.
---

# LaTeX Glossaries and Acronyms

Use this skill for in-document glossaries, acronym lists, and indexes. Bibliographic references belong to the bibliography workflow; do not use glossary entries as a substitute for citations.

## Inspect the existing setup

- Check the document class, package configuration, build command, and any existing glossary definitions or generated lists before editing.
- Follow the project's current `glossaries` or `glossaries-extra` setup. Their options and abbreviation features differ; do not mix commands or replace the package without a concrete reason.
- Check whether the project uses `latexmk`, a build script, or an editor recipe to run glossary indexing. Preserve that workflow and follow the installed package's documentation for the required indexer and options.

## Define and use entries

- Define each term or abbreviation once, in the project's established definitions file or preamble location. Preserve spelling, capitalization, plural forms, and domain-specific meaning.
- Use the package's entry commands consistently so first-use expansion, subsequent short forms, pluralization, and capitalization work as intended. Do not manually type a short form when the document expects tracked acronym usage.
- Write concise, self-contained descriptions. Add cross-references only when they help readers find a related concept; avoid duplicate entries for the same term.
- Keep glossary selection and printing consistent with the requested output: determine which entry types are enabled, which used or unused entries should appear, and where each list belongs.
- Use labels and references according to local conventions. Check that entry names and sort keys produce the intended order, especially for symbols, accented characters, and capitalization.

## Build and validate

- Run the project's normal build, including the glossary/indexing step when it is not automated. A typical manual workflow needs a LaTeX pass, the configured glossary processor, and further LaTeX passes; use the project's actual engine, processor, and options rather than assuming a universal command.
- Verify that lists are generated, entries appear in the expected order, references resolve, and first-use behavior is correct in the rendered document.
- Check the log for missing glossary files, indexer errors, duplicate labels, and unresolved references. Report any build-tool limitation rather than silently omitting the generated list.
