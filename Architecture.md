# Architecture

Chronograph is a frontend-only Progressive Web App built with React 19, TypeScript 6 and Vite 8.

## Key ideas
- **Accurate timing:** the timer stores its end time, not a counter that ticks down, so it stays correct through
  background throttling, sleep and reloads (ADR 0002).
- **Pure core:** parsing durations, the timer state machine, recent timers and keyboard handling are pure functions with
  full unit tests.
- **Local storage** with versioned payloads and migrations (ADR 0003).
- **Offline:** a generated service worker precaches every file, with no runtime caching. Updates are offered, never
  forced (ADR 0004).
- **Hosting:** GitHub Pages as a project site, deployed by GitHub Actions. Security headers are set with meta tags,
  because Pages can't set custom headers (ADR 0005).

## Documents in the repository
- [Design: `docs/architecture/chronograph.md`](https://github.com/dirkharrington/chronograph/blob/main/docs/architecture/chronograph.md)
  covers the component tree, states, modules, data flow, storage schema, theme tokens, threat model and plan.
- [Decisions: `docs/adr/`](https://github.com/dirkharrington/chronograph/tree/main/docs/adr)
  - 0001 Stack
  - 0002 Timer accuracy
  - 0003 Persistence
  - 0004 Offline strategy
  - 0005 Hosting on GitHub Pages
- [Contracts: `contracts/`](https://github.com/dirkharrington/chronograph/tree/main/contracts) define the module
  interfaces and the asset manifest schema.
