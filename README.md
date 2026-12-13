# GALFOLD — Research Website

The standalone, research-first website for GALFOLD.

This repository is intentionally separate from the scientific research/code repository.

## Preview locally

Python 3:
```bash
python -m http.server 8000
```
Then open `http://localhost:8000/`.

## Deployment

The static website is configured for GitHub Pages using GitHub Actions. In repository Settings → Pages, select **GitHub Actions** as the build and deployment source. The workflow deploys the root directory on pushes to `main`.

## Structure

- `index.html` — scientific overview, research status, methodology, evidence, roadmap, collaboration
- `styles.css` — responsive visual system
- `script.js` — accessible mobile navigation
- `assets/` — GALFOLD visuals

## Scientific accuracy

This site distinguishes implemented computational foundations, previously audited reference values, and planned research. It does not claim that a trained end-to-end 2D-to-3D reconstruction system, instrument-aware synthetic observations, or validation against real telescope data are complete.

## Licensing and attribution

The existing MIT license in this repository is retained. It does not grant rights to the GALFOLD name or logo, nor to third-party scientific images, simulations, datasets, or other materials. The included GALFOLD SVG and conceptual inference animation are copied from the GALFOLD project repository; preserve their attribution and project context. Third-party media remains subject to its original terms.
