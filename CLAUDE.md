# GitHub profile

`README.md` shows `assets/profile.svg`, a hand-written SVG. No build step, no tests.

- GitHub loads the SVG through `<img>`: no scripts, external fonts or external images inside it.
- After an edit, open the SVG in a browser and check the text still fits; system fonts differ in width.
- Keep the alt text in `README.md`, the `<desc>` in the SVG and the portfolio wording in sync.
- `profile/*.svg` is generated daily by `.github/workflows/stats.yml`; change colours there, not only in the files.
