# Development

## Requirements
- Node 26 (see `.nvmrc`)
- For end-to-end tests: Playwright's Chromium (`npx playwright install chromium`)

## Commands
```bash
npm ci               # install from the lockfile
npm run dev          # dev server with hot reload
npm run lint         # ESLint
npm run typecheck    # tsc -b
npm run test:ci      # Vitest with the 100% coverage gate
npm run e2e          # Playwright on desktop and phone (builds and serves on port 4173)
npm run build        # production build in dist/
npm run preview      # serve dist/ locally
```

## Rules the checks enforce
- Coverage is 100% for statements, branches, functions and lines. Any exclusion is listed with a reason in
  `vitest.config.ts`.
- Every bundled sound, photo, font and icon is CC0, public domain or (fonts only) OFL, and has an entry in `ASSETS.md`
  and `src/assets/manifest.json`. A test checks this.
- Colours, spacing and type come from theme tokens, and both light and dark must read well.
- Desktop (1024 px and up) is the main layout. Phones down to 360 px must work, with 44 px touch targets.
- Every view passes axe with no violations.

## Contributing
`main` only accepts pull requests with both required checks green:
1. Branch from `main`.
2. Make the change with tests, and keep coverage at 100%.
3. Run `npm run lint`, `npm run typecheck`, `npm run test:ci` and `npm run e2e`.
4. Open a pull request.

Every merge to `main` deploys the live site. Dependabot PRs are never auto-merged for that reason.

## Deployment
`.github/workflows/pages.yml` runs on every push to `main`:
1. CI and the security gates.
2. Build, then check the built output (`.github/scripts/check-dist.mjs`).
3. Deploy to GitHub Pages.
4. Check the live site (`.github/scripts/check-pages.sh`).

The site is served at `/chronograph/`. The base path is set at build time; see ADR 0005.
