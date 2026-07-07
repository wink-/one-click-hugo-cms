---
type: Setup
title: Setup
description: Install, run, test, and build instructions for One Click Hugo CMS.
tags: [setup, yarn, hugo, cypress]
timestamp: 2026-07-06T00:00:00Z
---

# Setup

## Requirements

- Node.js compatible with the project `.nvmrc` (`16`).
- Yarn 1.22.17 on Netlify, or npm locally as documented in README.
- Hugo is provided through `hugo-bin` for npm scripts.

## Install

```bash
yarn
```

or:

```bash
npm install
```

## Run

```bash
yarn start
```

or:

```bash
npm start
```

## Test And Build

```bash
yarn lint
yarn build
yarn cypress:run
```

For documentation-only changes, avoid dependency installation and use lightweight checks such as JSON/TOML/YAML syntax where available plus `git status`.
