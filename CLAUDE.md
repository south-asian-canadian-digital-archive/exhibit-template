# CLAUDE.md — exhibit-template

GitHub **template** repository for SACDA exhibits (South Asian Canadian Digital
Archive). Each exhibit is its own repo made with "Use this template". The site's
`embedded_exhibits` Drupal module (a submodule of the `isle` repo) shows the build
inside an Exhibit page, in a declarative shadow root. README.md is the author guide.

## Layout

| Path | What |
|---|---|
| `exhibit.config.js` | `tag` (custom element name, unique per exhibit), fallback `title`/`description` |
| `src/pages/**/*.svelte` | one page per file; `index.svelte` is the first page; a page exports `meta` |
| `src/lib/exhibit.ts` | `href()` for links between pages, `asset()` for files in `public/` |
| `src/server.ts`, `src/client.ts` | SSR render of each page; hydration entry |
| `src/styles/shadow.css` | styles inside the shadow root (`:host`, not `:root`) |
| `public/global.css` | loaded into the document — the only place `@font-face` works |
| `scripts/build.js` | renders pages to `dist/pages/*.html`, bundles the client, writes `dist/exhibit.json` |
| `scripts/validate.js`, `rules.js` | checks a build against the module's contract (file types, placeholders) |
| `scripts/preview.js` | serves `dist/` the way the site does |
| `.github/workflows/build.yml` | on push to `main`: check, build, commit `dist/` to the `build` branch |

## Commands

```bash
pnpm install
pnpm dev        # vite dev server (?page=chapter-1)
pnpm check      # svelte-check
pnpm build      # dist/
pnpm validate   # dist/ against the build contract
pnpm preview    # http://localhost:4173/, closest to the real site
```

Node 22+, pnpm 10.

## Contract with embedded_exhibits

`dist/exhibit.json` (schema 1), `pages/*.html`, asset URLs written with
`/__EXHIBIT_ASSET_BASE__/`, page links with `__EXHIBIT_PAGE_BASE__`, web file types
only, no symlinks. Change the template and the module together.

## Rules that bite

- Never write root-absolute URLs (`/exhibits/...`, `/photo.jpg`): use `href()` / `asset()`
  or imports.
- Content must be in the HTML at build time; text fetched in `onMount` is not indexed.
- `document.querySelector()` cannot see into the shadow root; use `bind:this`.
- `build` is written only by CI. Roll back by reverting on `main` (or `drush exrb` on
  the site for a quick switch).
- Branch protection for exhibit repos is a GitHub org ruleset; the site only creates the
  webhook.
- `dist/` and `node_modules/` are gitignored on `main`.
- Never add AI attribution to commits.
