# Project Context

## Purpose
chatgpt.js delivers a lightweight, browser-first JavaScript library that exposes helpers, observers, and UI shims for interacting with the ChatGPT web UI. It powers user scripts, browser extensions, and embeddable widgets that need to control ChatGPT conversations without server-side dependencies.

## Tech Stack
- Vanilla JavaScript (ES2020+) targeting modern browsers + Greasemonkey/Tampermonkey environments
- Node.js + npm scripts for tooling (build, lint, docs preview)
- Docsify-powered documentation site served from `/docs`
- Shell utilities: `@adamlui/minify.js` for bundling, `@adamlui/scss-to-css` (optional) for style assets

## Project Conventions

### Code Style
- Flat ESLint config (`eslint.config.mjs`) is the source of truth: 120 char line cap, single quotes, no dangling commas, no trailing spaces.
- Globals for browser/Greasemonkey/Chrome extension contexts are declared in ESLint to avoid inline disables.
- Favor descriptive camelCase for functions + variables, PascalCase for classes, and lower-hyphen filenames (e.g., `build.sh`).
- Comments are concise and used sparingly—only for non-obvious intent.

### Architecture Patterns
- Core library (`chatgpt.js`) exposes an object-oriented API that wraps ChatGPT DOM nodes and events; it avoids bundlers to remain copy/paste friendly.
- Starters (`starters/` directory) showcase integration patterns for Chrome extensions, Greasemonkey scripts, etc., mirroring the main API surface.
- Build outputs are single-file minified artifacts placed in `dist/` for CDN distribution.

### Testing Strategy
- No automated test suite today; quality gates rely on ESLint (`npm run lint`) plus manual verification within ChatGPT and extension environments.
- Critical flows (DOM observers, command helpers) should be validated manually in both default ChatGPT theme modes before merging.

### Git Workflow
- Default branch: `main`. Fork + feature branch per PR is recommended; no custom naming enforced.
- Release bumps use `npm run bump:{patch|minor|major}` which updates manifests, READMEs, Greasemonkey starter metadata, builds `dist/chatgpt.min.js`, and optionally publishes to npm.
- Contributors should run `npm run lint` and rebuild `dist/chatgpt.min.js` (when code changes affect the library) before opening a PR.

## Domain Context
- Library operates entirely inside ChatGPT’s client DOM, so selectors/event hooks must tolerate frequent UI updates; resilience patterns (query retries, MutationObserver guards) are common.
- Multilingual docs exist under `docs/<lang>` and must stay in sync when updating user-facing instructions.
- Downstream consumers include browser extensions, bookmarklets, and npm users pulling `@kudoai/chatgpt.js` for client-side automation.

## Important Constraints
- Strictly client-side: no backend services or secret management in this repo.
- Must preserve compatibility with userscripts (no assumptions about bundlers or module loaders).
- Distributed under MIT; assets (logos, partner images) come from `assets/` and must respect provided licenses.

## External Dependencies
- ChatGPT web application DOM (primary integration surface)
- jsDelivr CDN for publishing `dist/chatgpt.min.js`
- GitHub Pages/Docsify for documentation hosting (`docs/`)
- Tooling packages: `@adamlui/minify.js`, `@adamlui/scss-to-css`, ESLint plugins (`@eslint/*`, `@stylistic/*`, `@html-eslint/*`), Docsify CLI
