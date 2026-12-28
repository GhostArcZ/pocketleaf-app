# Pocketleaf website

One static page (`index.html`, `style.css`) for GitHub Pages. No build step, and nothing is loaded from other sites.

- **When the app is on Google Play:** change `data-play="soon"` to `data-play="live"` at the top of `index.html`.
  The "Coming soon" labels become Google Play links.
- **If the address changes:** replace `https://ghostarcz.github.io/pocketleaf-app/` in `index.html` and `404.html`.
- **Art** comes from the app's own drawings. In the app's project, Pip and the icon are in `core/designsystem/art/Pip.kt`, the hill
  and the week under Pip in `feature/day/TodayPocket.kt`, and the patches and denim in `design/v2/art.py`. Pip at the top of the
  page is written into `index.html`, so his leaves and eyes can move; everywhere else he is `img/pip-*.svg`.
- **Pictures** in `img/` are the app's own screenshots (or part of one) with sample data, light and dark (`<name>-light.webp`, `<name>-dark.webp`).
- **The charts** are drawn in `index.html` with the figures from the app's own sample data, in the app's chart colors. A few lines of
  script at the end of the page make them answer to a tap. Charts that need Pro say so.
- **The font** is Google Sans Flex, cut down to Latin, under the SIL Open Font License (`fonts/OFL.txt`).
- The privacy policy stays in its own repository, `pocketleaf-privacy`.

© 2026 Sagara. All rights reserved.
