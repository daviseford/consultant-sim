# AGENTS.md

Guidance for working in **Consultant Simulator** (a Phaser CE 2 browser game).

## Commands

- Install dependencies: `npm ci`
- Development server (webpack watch + BrowserSync): `npm run dev` (set `PORT` if port 3000 is occupied)
- Production bundle: `npm run deploy` (outputs `dist/bundle.js` and `dist/vendor.bundle.js`)
- `npm test` is a legacy script referencing an uninstalled `standard` binary; do not rely on it.

## Architecture

- Phaser CE 2.12 browser game built with Babel 6 and Webpack 1 (`webpack.config.js` / `webpack.production.config.js`).
- Source layout: `src/main.js` entry point, `src/states/`, `src/levels/`, `src/helpers/`, `src/hud/`, and `src/sprites/`.
- Pass the actual `Phaser.Game` instance (`this.game`) to sprite constructors; Phaser CE 2.12 rejects `Phaser.State` objects.
- Keep gameplay coordinates independent from display scaling. Logical viewports are `1280x704` in landscape and `704x704` in portrait (`src/main.js`).

## Interface and design guidelines

See `.impeccable.md` for full design context and brand direction. Key invariants:

- Preserve the existing pixel art, warm palette, consulting satire, and lightweight arcade presentation.
- Scale the complete game uniformly within the available viewport with intentional letterboxing; never stretch, crop, or independently scale axes.
- Maintain keyboard and touch input parity when changing controls (`index.html` touch controls).
- Respect phone safe areas, orientation changes, and coarse-pointer touch targets.
- Keep interface chrome quiet so gameplay remains visually dominant.

## Working agreements

- Keep changes compatible with the existing Babel 6 / Webpack 1 toolchain unless an upgrade is explicitly requested.
- Run `npm run deploy` after source changes and verify the affected flow in Chrome at desktop and mobile viewport sizes.
- Do not edit generated files in `dist/` by hand; rebuild them with `npm run deploy`.

## Production deployment

- Production is served from `s3://daviseford.com/consultant_simulator/` through CloudFront distribution `EOV559H6J3O6V`.
- Build first with `npm run deploy`, then upload `index.html`, `dist/bundle.js`, `dist/vendor.bundle.js`, and any new assets under that prefix.
- Never sync or delete the whole `daviseford.com` bucket; it hosts unrelated sites and files.
- Configure HTML and stable-named JS bundles to revalidate rather than caching indefinitely.
- Invalidate `/consultant_simulator/*` in CloudFront after uploading and verify the live HTTPS URL in Chrome.
- S3 bucket versioning is enabled, though saving a local backup of the current prefix before a release is still recommended.
