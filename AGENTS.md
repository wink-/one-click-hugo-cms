# Agent Instructions

This repository is a Hugo template integrated with Decap CMS, Netlify Identity/Git Gateway, webpack, PostCSS, and Cypress.

## Project Shape

- Hugo source lives in `site/`; generated output goes to `dist/`.
- Webpack/PostCSS assets live in `src/`.
- Decap CMS configuration is `site/static/admin/config.yml`.
- Cypress tests live in `cypress/`.

## Commands

- Install: `yarn` or `npm install`.
- Run: `yarn start` or `npm start`.
- Build: `yarn build` or `npm run build`.
- Lint: `yarn lint` or `npm run lint`.
- Test: `yarn cypress:run` or `npm run cypress:run`.

## Guardrails

- Do not overwrite `README.md`; update only the marked `PROJECT-DOCS` block if needed.
- Do not edit generated `dist/` output unless explicitly requested.
- Keep CMS collection paths aligned with Hugo content paths.
- Do not install dependencies for documentation-only tasks.

<!-- PROJECT-DOCS:START -->
## Project Docs

- Start with `docs/index.md` for the OKF documentation map.
- Do not overwrite `README.md`; add docs links only inside a marked `PROJECT-DOCS` block.
- Update `docs/status.md` and `docs/log.md` when project state changes.
- Prefer lightweight validation for docs-only changes when dependencies are not installed.
<!-- PROJECT-DOCS:END -->
