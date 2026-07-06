---
type: Architecture
title: Architecture
description: Runtime shape and key files for One Click Hugo CMS.
tags: [architecture, hugo, decap-cms, netlify]
timestamp: 2026-07-06T00:00:00Z
---

# Architecture

## Runtime

- Hugo generates the static site from `site/` into `dist`.
- Webpack builds frontend assets from `src/`.
- Decap CMS is configured under `site/static/admin/config.yml` and uses Netlify Git Gateway.
- Netlify builds with `yarn build` and publishes `dist`.

## Key Files

- `package.json` defines lint, development, build, preview, and Cypress scripts.
- `netlify.toml` configures Netlify build, dev framework, and Cypress plugin.
- `site/` contains Hugo content, layouts, data, static assets, and `site/hugo.toml`.
- `src/` contains source assets processed by webpack/PostCSS.
- `webpack.*.js`, `postcss.config.js`, and `.eslintrc.yml` configure the asset pipeline and linting.

## Data Flow

1. Editors update content through Decap CMS or files under `site/content`.
2. Hugo renders content and layouts.
3. Webpack emits bundled assets.
4. Netlify publishes the generated `dist` directory.
