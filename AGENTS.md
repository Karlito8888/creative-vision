# creative-vision

## Commands

- `vp run gate` runs `astro check`, `vp check` (Oxfmt, Oxlint type-aware, from `vite.config.ts`) and `astro build`: the CI gate. `.astro` files are covered by `astro check` only.
- `vp run dev` and `vp run preview` serve on port 4360 (set in the package scripts).

## Content

- Gallery folders under `src/assets/images/gallery/<folder>/` are globbed and sorted by the numeric prefix of the file name; `Gallery.astro` serves a `getImage` 1600 px source to the lightbox.
