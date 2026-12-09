# shipd.fyi

The landing page for shipd.fyi: the front door for every app launching under shipd.fyi, with one central sign-in at [id.shipd.fyi](https://id.shipd.fyi/).

![shipd.fyi home page](docs/screenshots/home.png)

`shipd.fyi` is a Hugo site (no theme, no JavaScript) built to deploy to GitHub Pages.

## Run it locally

Styling is Tailwind CSS v4 (utilities in the layouts; theme tokens in `@theme` in `assets/css/input.css`). The built stylesheet is committed at `static/css/main.css`, so plain `hugo server` works as-is; rebuild it after editing `assets/css/input.css` or any class in `layouts/`:

```bash
npm install        # once
npm run build:css  # tailwindcss -> static/css/main.css (minified)
hugo server -D
# open http://localhost:1313/
```

While editing classes, `npm run watch:css` rebuilds on change. The GitHub Pages workflow runs `npm ci && npm run build:css` before Hugo, so the committed CSS is only a local convenience.

Build the production site into `public/`:

```bash
hugo --gc --minify
```

## Add an app

Apps on the home page come from `data/apps.yaml` — add one block and it appears in the directory (and in Featured if `featured: true`):

```yaml
  - name: "Example"
    host: "example.shipd.fyi"
    description: "One plain line on what it does."
    status: "live"   # or "soon" — soon apps render as a non-linked card
    featured: false
```

Site wording (intro, auth host) lives in `params:` in `hugo.yaml`. Brand tokens (harbour-ink palette, fonts) live in the `@theme` block of `assets/css/input.css`; everything else is Tailwind utilities in `layouts/`. The logo mark is `static/logo.svg` (also the favicon).

## Deploy to GitHub Pages

1. Push this repo to GitHub (e.g. `ubgo/shipd`).
2. Repo **Settings → Pages → Build and deployment → Source: GitHub Actions**. Pushes to `main` then deploy via `.github/workflows/hugo.yaml`.
3. **Settings → Pages → Custom domain: `shipd.fyi`**, and enable **Enforce HTTPS** once the certificate is issued.

### DNS at the apex

GitHub Pages serves the apex domain from these IPv4 addresses. In Cloudflare DNS for `shipd.fyi`, point the apex `@` (root) at all four, and add a `www` CNAME to the GitHub Pages host (`<owner>.github.io`):

```
@    A     185.199.108.153
@    A     185.199.109.153
@    A     185.199.110.153
@    A     185.199.111.153
www  CNAME <owner>.github.io
```

Notes: `*.shipd.fyi` dev-preview names and `id.shipd.fyi` are separate records/apps and are not touched by the apex records above. If the apex records are proxied (orange cloud), verify GitHub Pages still verifies and issues its certificate; DNS-only (grey cloud) on the apex records is the reliable default.

## Layout of the page

1. Floating pill nav — sail mark + wordmark, Apps, a quiet Sign in (`id.shipd.fyi`), and the amber `Get Slab` button.
2. Intro — "We ship apps.", one paragraph on publishing and selling, Get Slab and browse actions.
3. Featured panel — Slab (`slab.shipd.fyi`), live now, with its Open Slab action.
4. The apps — one row per app from `data/apps.yaml` (currently Slab), plus a dashed "More apps coming" row.
5. One account line — every app signs in through `id.shipd.fyi`; mentioned once, quietly.
6. Footer — the big `shipd.fyi` statement line over one small credit row.
