# creative-vision: hard requirements

- A push to `main` deploys the Worker through `cloudflare/wrangler-action` and is a production write: never push without Charles's "yes".
- The site is live on two domains, one build per domain, credit follows the host: keep both builds working.
- The gate is `vp run gate` (`astro check`, `vp check`, `astro build`); `.astro` files are covered by `astro check` only.
- Never pipe build output into `head` (or any early-closing reader): SIGPIPE kills the image pipeline mid-way and leaves `dist` incomplete. Let the build finish.
- `src/data.ts` is the single content source (identity, nav, services, portfolio categories, client logos).
- No UI framework: interactivity is browser-native (`popover`, `<dialog>`, `scroll-snap`, `@view-transition`), with two scripts in total (`Lightbox.astro`, `contact.astro`).
- Dark theme only; tokens live in `src/styles/global.css`.
- The client marquee is the only self-running animation and stays off under `prefers-reduced-motion`; its duplicated list stays `aria-hidden`.
