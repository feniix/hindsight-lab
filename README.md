# Hindsight Memory Lab

An interactive visual explainer for [Hindsight](https://github.com/vectorize-io/hindsight)
memory: run `retain`, `recall`, and `reflect` against a simulated memory bank and
watch an observation change without losing its history.

Extracted from the `/demos/hindsight-lab/` page of
[feniix-hq.net](https://feniix-hq.net) so it can be deployed on its own.

## Stack

- [Astro](https://astro.build) static output, no UI framework.
- Plain CSS and a single inline `<script>`; the lab is a browser-side
  simulation with no backend and no network calls.
- A `<noscript>` walkthrough keeps the page readable without JavaScript.
- Served as static assets from a Cloudflare Worker (`wrangler.jsonc`).

## Develop

```sh
pnpm install
pnpm dev        # http://localhost:4321
pnpm check      # astro check (types + templates)
pnpm build      # writes dist/
pnpm preview    # serve dist/ locally
```

## Deploy

The Worker serves `dist/` as static assets and runs no server-side code.

```sh
pnpm deploy     # astro build && wrangler deploy
```

Before the first deploy:

1. Optionally set `site` in `astro.config.mjs` to your public URL so the page
   emits canonical and Open Graph URL tags.
2. Optionally add a custom domain under `routes` in `wrangler.jsonc`.
   With `workers_dev: true` the Worker is also reachable on your
   `*.workers.dev` subdomain.

Connecting the repository to Cloudflare Workers Builds also works: build
command `pnpm build`, deploy command `npx wrangler deploy`.

## Layout

```
src/
  layouts/BaseLayout.astro   head metadata, page shell, footer
  pages/index.astro          the lab: markup, styles, and simulation script
  pages/404.astro
  styles/global.css          design tokens (light/dark) and base styles
public/
  favicon.svg, robots.txt
```
