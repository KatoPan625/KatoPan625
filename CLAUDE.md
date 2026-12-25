# GitHub profile

`README.md` is minimal on purpose: one pixel-art banner (`assets/desk.svg`), the role and portfolio link, and a single quiet line of project links (with live links for DocSheet and Student OS). No badges, stats cards, emoji or mascots. No build step, no tests.

- `assets/desk.svg` is the active banner (`192×96` pixel grid with `shape-rendering="crispEdges"`). GitHub loads it through `<img>`: no scripts, external fonts or external images inside it.
- Draw lettering in `assets/desk.svg` as pixels/paths (not `<text>`) so Vietnamese diacritics stay exact across systems; keep animations calm and looping.
- `assets/desk-still.svg` is the same drawing without animation. `README.md` picks it for reduced motion through `<picture>`, because Chromium ignores that media query inside an `<img>` SVG. Edit both files together.
- After editing the SVG, open it in a browser at desktop (~846px) and phone (~340px) widths on both light and dark backgrounds to verify legibility and contrast.
- `assets/profile.svg`, the earlier card, is not shown any more.
- Keep the role in `README.md` in sync with the portfolio.
- `profile/*.svg` is generated daily by `.github/workflows/stats.yml`; change colours there, not only in the files.
