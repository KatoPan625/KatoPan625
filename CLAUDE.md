# GitHub profile

`README.md` is plain text on purpose: name, role, portfolio link. Keep it minimal. No build step, no tests.

- `assets/profile.svg`, the earlier card, is not shown any more. The next two notes apply only if it comes back.
- GitHub loads the SVG through `<img>`: no scripts, external fonts or external images inside it.
- After an edit, open the SVG in a browser and check the text still fits; system fonts differ in width.
- Keep the role in `README.md` in sync with the portfolio.
- `profile/*.svg` is generated daily by `.github/workflows/stats.yml`; change colours there, not only in the files.
