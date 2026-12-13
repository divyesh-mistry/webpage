# Dr. Divyesh A. Mistry - Research Portfolio

Public research and professional website for **Dr. Divyesh A. Mistry**, computational materials scientist.

The site presents work across molecular dynamics, discrete dislocation dynamics, fracture and plasticity, advanced structural alloys, high-performance computing, and reproducible research software.

## Website

Production site: `https://divyesh-mistry.github.io/webpage/`

## Main Pages

- `index.html` - professional profile, featured contributions, prospective research direction, experience, teaching and supervision, education, service, and contact
- `publications.html` - published articles, manuscripts under review, public preprint links, research software, conference contributions, and BibTeX citations
- `ppbDD.html` - research overview for the ASME prior-particle-boundary DDD study
- `md-superalloys.html` - nickel-superalloy MD study, source-attributed quantitative evidence, contribution statement, model scope, and simulation
- `polyDDD.html` - public polycrystalline tungsten DDD workflow, versioned citation, and reuse terms

## Professional Documents

- `files/Divyesh_CV.pdf` - public curriculum vitae, replaced on 13 December 2026 with the author's final four-page CV after compilation, page-by-page visual review, and hyperlink checks

## Images and Motion

- `img/research-banner.jpg` - multiscale banner used behind the homepage name
- `img/web/` - resized, compressed copies of the original photographs and publication certificate
- Original photographs are retained in their existing folders.
- `img/research_updates/nickel-md-crss-regimes.png` renders the original CRSS plot from the author's arXiv:2504.16409v3, Figure 6. Axes, data, and fitted curves are retained; the webpage links to the source and full-size image.
- `video/previews/` contains smaller H.264 playback copies with fast-start metadata. All decoded source frames are retained. The four original videos remain unchanged and are linked from the research pages.
- Muted simulation previews loop automatically when visible and pause off screen or in a hidden tab. Native controls remain available, manual pause is respected, and reduced-motion preferences disable automatic playback. Videos use `preload="none"` before entering view.
- The pages use system fonts and local CSS/JavaScript without a framework or external icon/font dependencies.

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000/`.

## Validation

```bash
python3 tools/check_site.py
```

The audit checks metadata, local links and anchors, assets and video posters, duplicate IDs, main/heading landmarks, accessible label/control references, image alt text and layout dimensions, safe external-tab attributes, simulation controls, citation targets, and sitemap coverage. GitHub Actions runs the same check on every push and pull request.

The software is described as publicly available research code. Its repository currently reserves reuse rights; the website does not imply a permissive open-source licence. The displayed version and BibTeX follow the repository's citation metadata.

For visual review, check all pages at desktop, tablet, and narrow mobile widths. Exercise the mobile menu with pointer and Escape, each output filter, citation disclosures, and the simulation controls. Navigation and output lists remain available without JavaScript.

Content provenance and publication-status decisions are recorded in `docs/content-sources.md`.

## Author

**Dr. Divyesh A. Mistry**<br>
Professional contact: `d.mistryg@gmail.com`
