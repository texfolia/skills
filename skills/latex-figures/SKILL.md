---
name: latex-figures
description: Add, organize, and troubleshoot figures in LaTeX documents. Use for image inclusion, captions, labels, subfigures, float placement, graphics formats, and figure layout.
---

# LaTeX Figures

Use this skill when a LaTeX document needs figures or has figure-related layout or build problems.

## Follow the project setup

- Inspect the document class, compiler, existing graphics packages, figure directory, and nearby figure conventions before editing.
- Use paths relative to the project's expected compilation root and match filename case exactly. Do not move or rename assets unless requested.
- Choose an image format supported by the configured engine. Prefer vector formats for diagrams when available and appropriate; use raster images for photographic content.

## Figure source and layout

- Use the project's existing `graphicx` and subfigure conventions. Avoid introducing competing packages for subfigures or changing global float behavior for a local layout issue.
- Set image size in relation to the surrounding text or column width, and preserve the image's aspect ratio unless distortion is explicitly intended.
- Provide concise, informative captions and stable labels; place labels where the project's conventions expect them so references resolve correctly. Refer to figures from the surrounding text when appropriate.
- Use float placement options as preferences, not guarantees. Avoid forcing placement or shrinking figures excessively as a first response to layout problems.
- If the document's class or workflow supports figure descriptions or alternate text, use the established mechanism when supplied or requested; do not invent unsupported commands.

## Validation

- Compile with the configured engine and check for missing-file errors, unresolved references, and overfull boxes.
- Inspect the rendered page when possible to verify scaling, placement, legibility, and that the figure is not clipped.
