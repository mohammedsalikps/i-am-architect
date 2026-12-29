# Contributing

This is a single-maintainer project. Issues and pull requests are welcome, but note that no license has been chosen yet (see the README), so please open an issue before investing in a large change.

## Setup

Requires Node.js 22.18 or newer and npm.

```bash
npm ci
cd backend && npm ci && cd ..
```

For local development without external accounts, run the mock backend (`npm run mock` in `backend/`) and the Vite dev server (`npm run dev` at the root). See the README for environment configuration.

## Checks to run before opening a pull request

```bash
npm run build                    # type-check and bundle the frontend
npm run verify                   # engine, scene and UI verification scripts
cd backend && npm run verify     # backend verification scripts
```

All three must pass. If your change touches the workspace UI, voice, or save/open flows, also consider the headless browser checks in `scripts/browser-checks/` (they need a local Chrome; see that folder's README).

When adding behaviour, extend the nearest `verify.ts` (or add a `*.verify.ts` and include it in the `verify` script). Verification scripts must not make real network calls.

## Conventions

- **Branches:** branch from `master`; use a descriptive prefix such as `feature/`, `fix/` or `docs/`. Do not push directly to `master`.
- **Commits:** a short imperative summary line describing what changed, with a body explaining why when it is not obvious. Keep unrelated changes in separate commits.
- **Architecture rules:** `src/engine` stays free of three.js and DOM imports, and every model mutation goes through `CommandExecutor`. See `src/engine/README.md` and `backend/README.md`.
- **Secrets:** never commit `.env` files, API keys, keystores or real project URLs. Only the value-free `*.example` templates belong in the repository.

## AI-assisted development

Parts of this project are developed with Claude Code. To keep that transparent:

- AI-assisted commits carry a `Co-Authored-By: Claude` trailer.
- All changes, AI-assisted or not, are reviewed by the maintainer before they are merged.
- History is never fabricated: no back-dated commits, no invented authors, and no rewriting of existing history to change attribution.

Contributors using AI tools are asked to follow the same practice and to run the checks above themselves rather than relying on a tool's claim that they pass.
