---
name: latex-debugging
description: Diagnose and fix LaTeX compilation, package, reference, and layout problems. Use when a document fails to build, reports warnings, or produces incorrect output.
---

# LaTeX Debugging

Use this skill to identify the cause of a LaTeX problem and fix it with the smallest reliable change.

## Diagnose first

- Reproduce the issue with the project's documented build command, if available. Inspect its configuration and compiler before assuming a default toolchain.
- Read the first relevant error in the log and its surrounding context. Later errors are often consequences of an earlier failure; do not start by patching the final cascade message.
- Classify the problem: source syntax, missing package or file, bibliography processor, unresolved references, engine incompatibility, or visual/layout warning.
- Inspect the affected source and nearby definitions for unclosed braces/environments, command spelling, filename case, and package-specific requirements.

## Fix carefully

- Make the narrowest change that addresses the root cause. Preserve the document's intended content, package stack, and build workflow.
- Do not suppress errors or warnings, comment out meaningful content, or delete project files simply to get a clean build.
- Avoid changing engines or replacing packages without evidence that the current setup is the cause and that the alternative is supported by the project.
- For layout issues, inspect the rendered result when possible. A warning may correspond to clipping or overlap even when the output compiles.

## Validate

- Re-run the relevant build after the fix. Run it enough times for generated references or citations to resolve.
- Confirm that the original failure is gone and check for regressions in the affected output. Report any remaining unrelated warnings distinctly from the issue addressed.
