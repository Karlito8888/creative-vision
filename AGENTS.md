# AGENTS.md — creative-vision

Static showcase site for Creative Vision (Dubai exhibition and interior company). Portfolio
piece, live at `https://creative-vision.charmaweb.com` and `https://creative-vision.charlesbourgault.com`
(one build per domain, credit follows the host). Same mould as `watchtower`.

## What is NOT here

| What | Where |
|---|---|
| General working rules, docs ladder, git, explicit agreement | `~/.omp/agent/RULES.md` |
| Workstation, code graphs, workflows | `~/.omp/agent/AGENTS.md` |
| Project identity, deploy identities and structural decisions | `~/.omp/agent/bank/creative-vision.md` |

## Stack

Astro 7 static output, Vite+ (`vp`, Bun underneath), TypeScript, no framework. Barlow and Barlow Condensed through
Astro's fonts API. Dark theme only, tokens in `src/styles/global.css`. Browser-native
interactivity only: `popover` menu, `<dialog>` lightbox, `scroll-snap` filmstrip on the home
page, `@view-transition`. Two scripts in total (`Lightbox.astro`, `contact.astro`). The
only self-running animation is the client marquee, off under `prefers-reduced-motion`.

## Layout

- `src/data.ts`: the single content source (site identity, nav, services, portfolio
  categories, client logos). Gallery folders under `src/assets/images/gallery/<folder>/` are
  globbed and sorted by the numeric prefix of the file name.
- `src/layouts/Base.astro`: head, header, footer, `global.css`.
- `src/components/`: `Header`, `Footer`, `PageHead`, `Gallery` (grid plus `getImage` 1600 px
  source for the lightbox), `Lightbox`, `Clients` (CSS marquee, duplicated list is
  `aria-hidden`).
- `src/pages/`: `index`, `services`, `portfolio`, `about`, `contact`, `404`.

## Gate and deploy

`vp run gate` (`astro check`, `vp check`, then `astro build`) is the CI gate. `vp check` formats with
Oxfmt and lints with Oxlint (type-aware) from `vite.config.ts`; `.astro` files are covered by
`astro check` only, and the pre-commit hook runs `vp staged`. A push to `main` deploys
the Worker through `cloudflare/wrangler-action`: a push is a production write. A `| head`
on the build output kills the image pipeline mid-way (SIGPIPE) and leaves `dist` incomplete;
let the build finish.
