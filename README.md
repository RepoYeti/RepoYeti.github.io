# repoyeti.com

The marketing/landing site for **RepoYeti** - a self-hosted, system-wide remote git manager
(a background daemon + mobile PWA that lets you run git from your phone, safely).

[![Discord](https://img.shields.io/badge/Discord-join_the_community-5865F2?logo=discord&logoColor=white)](https://discord.gg/PsWpeNUzhk)

- **Live:** https://repoyeti.com
- **Hosting:** GitHub Pages (this repo, `RepoYeti/RepoYeti.github.io`), served from `main` at the root.
- **Domain:** `repoyeti.com` (custom domain in `CNAME`), DNS on Cloudflare pointing the apex + `www`
  at GitHub Pages. `app.repoyeti.com` is a **separate** record (the daemon's own tunnel) and is not
  touched by this site.

## What's here

A single static page, no build step.

- `index.html`: the whole page. Inline CSS; the Figtree font is self-hosted (see `fonts/`); three small
  inline scripts (the Connections analytics pixel loader, which skips localhost, the dismissible
  notice's localStorage memory, and the hero: recording, yeti and snow) plus JSON-LD structured data.
- `fonts/`: the Figtree `wght` latin subset from `@fontsource-variable/figtree` (OFL), served from this
  origin so no third-party stylesheet sits in the render path.
- `shots/`: real captures of the app at 2x, taken from a demo daemon over made-up repos
  (`scripts/make-demo-workspace.ts` in the app repo), and `hotfix.mp4`, a recording of the same app.
  Open a `.json` file once before shooting a diff: the diff gutter's icon font only loads with it.
  `scene-*.webp` and `yeti-*.webp` are drawings (made with an image model from the owner's own yeti),
  never product screens; `scene-cabin.webp` has a hole where the monitor is and the real capture sits behind it.
  The hero's slope is a curve in the page script, in the units of `scene-hero.webp`: redraw one, redraw both.
- `favicon.svg` - the mark.
- `CNAME` - the custom domain GitHub Pages serves.
- `.nojekyll` - skip Jekyll processing (we serve the file as-is).

## Editing

Edit `index.html` and push to `main`. GitHub Pages redeploys automatically.

## Checks

`scripts/copy-budget.mjs` runs in CI on every push that touches the page, and locally with
`node scripts/copy-budget.mjs`. It enforces two things the owner cares about:

- **No em-dashes in visitor-facing copy.** A hard zero. Use a comma, colon, semicolon or a
  full stop. Dashes inside `<style>` or `<script>` comments are ignored.
- **The page does not quietly grow back.** Length is a ratchet against the baseline in
  `scripts/copy-budget.json`, not a fixed bar, so the page may shrink freely and drift up a
  little. Cut copy on purpose? Re-record it with `node scripts/copy-budget.mjs --update` and
  commit the new baseline.

It measures what a visitor actually reads, so collapsed `<details>`, elements with a `hidden`
attribute and `<noscript>` do not count. A naive word count reads about three times high.

To see a change rather than measure it, screenshot it as [docs/screenshots.md](docs/screenshots.md) describes (the `shotpage.mjs` tool, which forces the scroll-reveal animations to their finished state first).
