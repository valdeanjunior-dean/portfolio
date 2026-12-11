<p align="center">
  <a href="https://valdeanjunior-dean.github.io/portfolio/">
    <img src="images/banner.png" width="100%" alt="Dean's Life in Pixels — pixel-art career trail">
  </a>
</p>

<p align="center"><b>My résumé as a pixel-art career trail — scroll and walk through 7+ years of software engineering.</b></p>

<p align="center">
  <a href="https://valdeanjunior-dean.github.io/portfolio/"><img src="https://img.shields.io/badge/live-site-E8A33D?style=flat-square" alt="Live site"></a>
  <img src="https://img.shields.io/badge/Astro-BC52EE?style=flat-square&logo=astro&logoColor=white" alt="Astro">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions">
  <a href="https://valdeanjunior-dean.github.io/portfolio/en/"><img src="https://img.shields.io/badge/lang-EN%20%2F%20PT-2c4a2a?style=flat-square" alt="EN/PT"></a>
</p>

## What is this

A scroll-driven trail across a night field: as you scroll, my character walks past one landmark per
career stop — **MCTI → HEX360 → VeraBet → Ana Gaming**. The whole thing is bilingual
([EN](https://valdeanjunior-dean.github.io/portfolio/en/) / [PT](https://valdeanjunior-dean.github.io/portfolio/pt/)),
and each language has its own downloadable résumé PDF. There are also a few easter eggs hidden along
the way. Go find them. 🕹️

## Tech

- **Astro + TypeScript**, static output, no client framework.
- **Tile-grid trail** on a night field: straight runs and 90° corners built from pixel-art tiles.
- **Scroll → polyline mapping**: scroll progress is mapped to a distance along the trail path, so the
  character walks the route instead of the page just sliding by.
- **Tests**: Vitest (unit) + Playwright (end-to-end), plus lint, format and type checks.
- **CI/CD**: private source repo → `pnpm check` + build in GitHub Actions → `dist/` pushed to this
  repo's [`gh-pages`](https://github.com/valdeanjunior-dean/portfolio/tree/gh-pages) branch via a deploy key.
- **Art pipeline**: landmarks are AI-generated in one consistent visual style, then cleaned up into
  real pixel art: downscaled to native size, palette-checked and pixel-snapped.

## Licensing

**The source code is private. This repo hosts only the built site** (on the
[`gh-pages`](https://github.com/valdeanjunior-dean/portfolio/tree/gh-pages) branch) and this page.

- ▶️ Live site: <https://valdeanjunior-dean.github.io/portfolio/>
- 🕰️ Old v1 site: tag [`legacy-v1`](https://github.com/valdeanjunior-dean/portfolio/tree/legacy-v1)

The trail is built on two great commercial tilesets whose licenses don't allow redistributing the
assets, even modified. So the source lives in a private repo, and only the built site is published
here. Huge thanks to their authors:

- [Modern Exteriors](https://limezu.itch.io/modernexteriors) by **LimeZu**
- [Cozy Town](https://shubibubi.itch.io/cozy-town) by **shubibubi**

## History

| Version | Year | What |
| --- | --- | --- |
| v1 | 2023 | *J Life in Pixel*: a small vanilla-JS game. Kept at tag [`legacy-v1`](https://github.com/valdeanjunior-dean/portfolio/tree/legacy-v1). |
| v2 | 2026 | This site: the career trail, rebuilt from scratch in Astro + TypeScript. |

## Coming next

- 🎮 **Game mode** at `/play`: walk the map freely, built with Phaser 3 and maps authored in Tiled.

## Contact

- 💼 [LinkedIn](https://www.linkedin.com/in/valdean-junior)
- 🌙 [Live site](https://valdeanjunior-dean.github.io/portfolio/)
