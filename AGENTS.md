# AGENTS.md

## Cursor Cloud specific instructions

### What this repo is

[Ink](https://github.com/vadimdemedes/ink) is a **single npm package** (not a monorepo): a React custom renderer for building terminal/CLI UIs. There is no database, Docker Compose stack, or HTTP dev server. End-to-end validation is **build + lint + Ava tests + optional example CLIs** in an interactive TTY.

### Prerequisites

- **Node.js ≥ 20** (see `package.json` `engines`). The library ships from compiled `build/` (`npm run build`; `prepare` runs on `npm install`).
- **Network egress to `registry.npmjs.org`** is required for `npm install`. Without it, installs hang or fail with `ECONNRESET` / TLS errors.

### Standard commands (see `package.json`)

| Goal | Command |
|------|---------|
| Install deps + build | `npm install` |
| Watch compile | `npm run dev` |
| Typecheck + lint + tests | `npm test` |
| Run an example CLI | `npm run example examples/<name>` (e.g. `examples/counter`) |

### Testing notes

- GitHub Actions runs `npm test -- --serial` with **`CI=false`** so terminal rendering behavior is exercised similarly to local dev (see `.github/workflows/test.yml`).
- Tests use **Ava** (serial, `node-pty` for subprocess cases) and **XO** for lint; typecheck is `tsc --noEmit` as part of `npm test`.
- Examples are run via `node --loader ts-node/esm` and do not require a separate build step beyond the main library `build/` output used by the package itself.

### Optional tooling

- **React DevTools**: `DEV=true` when running an example, plus `npx react-devtools` in another terminal (optional peer `react-devtools-core`).
- **Kitty-style terminals** unlock richer keyboard metadata for `useInput`; not required for core development.
