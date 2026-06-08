# SMF-PSNN Project Website

Static project page for:

> High-Precision RGB-NIR Vision-Tactile Sensor via Neural Inverse Rendering for Robotic Perception

Yuankai Lin, Xiaofan Lu, and Hua Yang. *IEEE/ASME Transactions on Mechatronics*, 2025.

Official paper: https://doi.org/10.1109/TMECH.2025.3640680

## Local Preview

From the repository root:

```powershell
python -m http.server 8100
```

Then open `http://127.0.0.1:8100`.

## Structure

```text
index.html
assets/
  css/style.css
  js/main.js
  images/
  fonts/
```

The site uses plain HTML, CSS, and JavaScript. It has no build step or framework dependency.

## Asset Sources

Paper figures were exported from the authors' publication source, converted to white-background WebP images, and trimmed only to remove excess whitespace. Their original aspect ratios are preserved.

This repository intentionally does not contain:

- An author manuscript or local paper PDF
- Research code, trained models, or datasets
- Unpublished supplementary material

## Copyright

Paper figures and project media remain the property of their respective authors and publishers. They may not be reused or redistributed without permission.

The bundled font files are licensed under the SIL Open Font License. License files are included in `assets/fonts/`.

## Publication Checklist

- Confirm the repository is intended to be public before enabling GitHub Pages.
- Recheck the IEEE metadata, citation, and DOI.
- Confirm all images are approved for public display.
- Verify navigation, external links, and responsive layouts.
- Verify the repository contains no manuscript PDF, source code, datasets, credentials, or private notes.
- Configure GitHub Pages only after the public release decision.
