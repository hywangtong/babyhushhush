# Repository Guidelines

## Project Structure & Module Organization

This repository contains a Chinese-language baby sleep sound player built as a static progressive web app (PWA), without a package manager or framework.

- `index.html` contains the interface, inline CSS, sound synthesis, playback controls, timers, and recording storage.
- `sw.js` implements offline caching; `manifest.webmanifest` defines installation metadata.
- Root-level `icon.svg`, PNG icons, and `dryer.mp3` provide application assets.
- `netlify.toml` publishes the repository root and configures response headers.
- There are no separate source, test, or build directories.

## Build, Test, and Development Commands

- `python -m http.server 8080` serves the repository locally, matching `.claude/launch.json`. Open `http://localhost:8080` to develop.
- `git diff --check` checks changes for whitespace errors before committing.

There is no build, dependency installation, lint, or automated test command. Netlify serves the files directly. Use an HTTPS deployment to verify service-worker registration: the current application registers it only when `location.protocol` is `https:`.

## Coding Style & Naming Conventions

Match the existing compact HTML, CSS, and JavaScript style. Nested HTML and JavaScript generally use one or two spaces; avoid unrelated reformatting. Use `const` by default, `let` for reassigned values, single-quoted JavaScript strings, camelCase functions such as `playNoise`, and uppercase constants such as `NOISES`.

Keep visible text in Simplified Chinese. Preserve accessibility labels, touch-friendly controls, reduced-motion support, and mobile safe-area handling. No formatter or linter is configured.

## Testing Guidelines

Testing is manual; no framework or coverage threshold is configured. For behavior changes, check:

- Noise and music playback together, looping, volume, pause/resume, and stop.
- Timer shutdown and night-mode entry/exit.
- Recording permission, import, playback, deletion, and persistence after reload; ordinary music imports remain session-only.
- Mobile layouts, especially iPhone Safari and Android Chrome playback and lock-screen controls.
- PWA installation, offline reload, and update behavior over HTTPS.

Update the `sw.js` cache version when changing cached assets, and maintain its `FILES` list when adding offline resources.

## Commit & Pull Request Guidelines

History currently contains only `Initial commit`, so no established commit convention exists. Use concise, imperative subjects, for example `Fix timer shutdown after resume`.

PRs should explain the change, link any relevant issue, and list manual checks and browsers tested. Include screenshots for interface changes and describe cache-update behavior when modifying offline resources.
