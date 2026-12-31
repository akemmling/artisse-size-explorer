# Dynamic size explorer for the Artisse™ Intrasaccular Device

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22037111.svg)](https://doi.org/10.5281/zenodo.22037111)

**→ [Open the explorer](https://artisse-size-explorer.ak-apps.de/)**  ·  [Background & methods](https://artisse-size-explorer.ak-apps.de/background.html)  ·  [Video walkthrough](https://youtu.be/-nHWv_m5mf4)

An interactive sizing chart for the Artisse™ intrasaccular device (Medtronic). The printed
sizing sheet can only list a handful of fixed compression/height pairs per device. This page
turns that into a continuous one: move a slider to any aneurysm width and read the device's
compressed height, for all twenty Artisse sizes.

Enter an aneurysm width and dome-to-neck height and the tool marks up to three geometrically
closest sizes, showing the resulting width compression and the protrusion into the neck. A
geometric match does not confirm clinical suitability.

## How it works, in one paragraph

A braided nitinol mesh conserves filament length: squeeze it narrower and it gets taller.
Treating the braid as a scissor mesh gives `H² + α²·W² = L²`. The Medtronic sizing sheet
publishes exactly two shapes per device — nominal width and height in air, and the compressed
height at the rated maximum average aneurysm width — which is two points for the two unknowns
`α` and `L`, so the curve through them is exact at both. Everything between and beyond those
two widths is a model estimate. The [background page](https://artisse-size-explorer.ak-apps.de/background.html)
sets this out step by step and names where every number comes from.

## Important

Only the two published endpoints per device are manufacturer figures. Every value between and
beyond them is an unvalidated estimate from a simplified model and has not been clinically
verified. This tool is for education and research; it does not replace the current Instructions
for Use, your own measurements, or professional consultation. The full disclaimer is at the
bottom of each page.

Disclosure: the author is a paid consultant for Medtronic, the manufacturer of Artisse. The size explorer was
developed independently, without funding, commissioning, review or endorsement by Medtronic. Artisse and
Medtronic are trademarks of their respective owners and are used for identification only. Legal notice and
privacy policy: https://artisse-size-explorer.ak-apps.de/legal.html

## Files

| File | Purpose |
|---|---|
| `index.html` | The explorer. Self-contained: no build step, no dependencies, no network requests — open the file and it works offline. |
| `background.html` | Model, data provenance, per-device fitted parameters, caveats. |
| `og-card.png` | Social/link preview image. |
| `sitemap.xml` | For search-engine submission. |

`stats/community.json` feeds the "Who is using this explorer" section at the foot of the page:
anonymous visitor counts by country and per day, pulled from GoatCounter every few hours by the
GitHub Actions workflow in `.github/workflows/community-stats.yml` (script:
`scripts/fetch_community_stats.py`, needs the repository secret `GOATCOUNTER_TOKEN`).

## How to cite this tool in your research

If this explorer informed work you publish, present or teach, please cite the archived version
rather than the bare web address — the archive is permanent and the URL may not be.

> Kemmling, A. (2026). *Dynamic size explorer for the Artisse™ Intrasaccular Device*
> [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.22037111

```bibtex
@software{kemmling_artisse_explorer,
  author    = {Kemmling, Andr\'e},
  title     = {{Dynamic size explorer for the Artisse Intrasaccular Device}},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.22037111},
  url       = {https://doi.org/10.5281/zenodo.22037111}
}
```

That DOI is the *concept* DOI: it always resolves to the current version. To cite one exact
snapshot instead, use its version DOI — v1.1 is
[10.5281/zenodo.22037133](https://doi.org/10.5281/zenodo.22037133).

## Author

Prof. Dr. André Kemmling, Clinic for Neuroradiology, University Hospital Marburg (UKGM), Germany
· <kemmling@uni-marburg.de>

## Licence

© 2026 André Kemmling. **All rights reserved** — see [`LICENCE`](LICENCE).
The tool may be used freely; its source, design and text may not be reproduced,
modified or redistributed without the author’s written permission.
