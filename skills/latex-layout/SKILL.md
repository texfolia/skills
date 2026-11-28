---
name: latex-layout
description: Diagnose and improve page layout and typography in LaTeX documents. Use for pagination, spacing, page geometry, headers and footers, line breaks, and content that overflows or lands awkwardly in the rendered output.
---

# LaTeX Layout

Use this skill to improve the rendered document while preserving its class, publication requirements, and established typographic conventions. For table-specific or figure-specific construction, use the relevant table or figure skill.

## Inspect before editing

- Check the document class, paper size, column layout, loaded packages, build command, and any publisher or institution requirements before changing layout settings.
- Reproduce the issue in the rendered PDF when possible. Read relevant compiler warnings, but do not assume a clean build means the pages look right.
- Locate the source of the problem: paragraph or heading structure, a long unbreakable item, a float, a page-style command, class defaults, or conflicting layout settings.
- Preserve template-controlled margins, fonts, heading styles, and page dimensions. Ask before relaxing a required format to improve appearance.

## Make targeted adjustments

- Fix the cause at the narrowest scope. Prefer revising awkward prose or using appropriate breakable constructs over shrinking type or changing global dimensions.
- Use the project's existing layout tools and conventions. Avoid adding packages or redefining class styles when a local, supported adjustment will do.
- Treat overfull boxes, widows and orphans, isolated headings, uneven pages, and delayed floats as visual problems to inspect in context—not as reasons to add blanket suppression or arbitrary spacing.
- Use manual page or line breaks and local vertical spacing only when the document's structure or a genuine design requirement calls for them. Avoid accumulating `\vspace`, forced breaks, or global `\sloppy` settings as patchwork.
- Keep related content together when needed, while avoiding float or page-break constraints that create large blank areas or prevent floats from being placed.

## Validate

- Rebuild with the project's documented toolchain, then inspect the affected pages at normal reading size and, for page breaks or spreads, check neighboring pages too.
- Check compiler warnings, clipping, collisions, float placement, and consistency with the rest of the document. Report any tradeoff where a template requirement limits the available fix.
