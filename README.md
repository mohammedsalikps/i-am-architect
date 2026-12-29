# i am Architect

A browser-based 3D construction design workspace: model a house from walls, pillars, beams, slabs, doors, windows and catalog-driven elements, by hand or through natural-language instructions that are turned into validated construction commands.

![TypeScript](https://img.shields.io/badge/TypeScript-5.6-3178c6)
![three.js](https://img.shields.io/badge/three.js-0.169-black)
![Node](https://img.shields.io/badge/Node-%E2%89%A5%2022.18-339933)

## Status

Work in progress (`0.1.0`), developed by a single maintainer.

- **Working and covered by the verification suite:** the construction engine, the command/undo pipeline, the AI command pipeline against mocked providers, project save/open, the backend's auth, project and AI routes against test doubles, and the workspace UI logic. `npm run build` and `npm run verify` pass on Node 22.
- **Requires your own accounts to exercise:** the real Supabase project, the real AI providers and the hosted deployment. Those paths have opt-in integration and smoke tests (`backend/integration/`) that are not part of `npm run verify`; this README makes no claim about their current state.
- **Staging deployment:** the repository is configured for a Vercel frontend at <https://iarchitect-staging.vercel.app> and a Render backend. Whether that deployment is currently live is not asserted here.
- **Android:** a Capacitor wrapper project exists under `android/`. It packages the same web build; building the APK is not part of the automated checks.

## Problem and approach

Sketching a building in a general 3D tool gives you meshes, not construction objects, and letting a language model edit a scene directly gives you changes that cannot be validated or undone.

This project keeps a typed construction model as the single source of truth. Every change, whether it comes from the mouse, a panel, the conversational "architect" workflow or an AI provider, is a structured command executed by one `CommandExecutor`, validated first and recorded in a shared undo history. The AI layer only ever proposes commands; it never mutates the model itself.

## Core features

- **Construction objects:** walls, pillars, beams, slabs, doors and windows, each with its own data model, store, factory and validator; doors and windows are hosted on walls.
- **Catalog-driven elements:** foundation, roof, stair, rooms, finishes, plumbing, electrical, interior and exterior items share one registry, store, command set and history controller.
- **Editing:** selection, move/resize/rotate manipulation, snapping, a measure tool, a material library, assemblies (grouped objects), and grouped undo/redo.
- **Furniture assets:** a small glTF asset library with thumbnails and placement snapping.
- **AI command pipeline:** a natural-language instruction becomes structured commands that are validated and then executed. Providers are interchangeable (OpenAI, Gemini, Anthropic, or a deterministic mock), and a deterministic path handles common selection edits without calling a provider.
- **Conversational architect workflow:** a deterministic, offline-first conversation from site and location to a staged house build and room-level edits, with optional voice input and speech output through the browser's Web Speech API.
- **Accounts and projects:** sign up/in/out and per-user project save/open through the backend, stored in Supabase PostgreSQL under Row Level Security, or in memory for local development.
- **Construction sequence and record book:** a generated construction sequence and a record-book panel derived from the model.

## Architecture

```mermaid
flowchart LR
    subgraph Browser["Frontend (Vite, TypeScript)"]
        UI["src/ui<br/>panels, command bar, voice"]
        Scene["src/scene<br/>three.js rendering"]
        Engine["src/engine<br/>stores, validators, history"]
        Exec["CommandExecutor<br/>the only mutation path"]
        UI --> Exec
        Scene --> Exec
        Exec --> Engine
        Engine --> Scene
        Engine --> UI
    end

    subgraph Backend["backend/ (Node, no framework)"]
        API["createServer()<br/>token checked on every request"]
        Auth["/api/auth/*"]
        Projects["/api/projects"]
        Interpret["/api/ai/interpret"]
        API --> Auth
        API --> Projects
        API --> Interpret
    end

    UI -- "HTTPS, Bearer user token" --> API
    Auth --> SupaAuth["Supabase Auth"]
    Projects --> SupaDB["Supabase PostgreSQL (RLS)"]
    Interpret --> Provider["AI provider selected by AI_PROVIDER<br/>Gemini / OpenAI / Anthropic"]
    Interpret -. "commands only, never executed server-side" .-> UI

    Android["android/<br/>Capacitor WebView shell"] -. "wraps dist/" .-> Browser
```

Key properties, as documented in `backend/README.md` and `src/engine/ai/README.md`:

- `src/engine` has no three.js or DOM imports; `src/scene` renders it and `src/ui` is the editor chrome.
- The backend relays AI output as commands; validation and execution happen client-side through `CommandExecutor`.
- The browser holds only the signed-in user's session tokens and the backend URL. AI provider keys and Supabase keys stay on the backend, which uses the anon key only and refuses a service-role key.
- The backend shares `src/engine` code with the frontend, so its Docker build context is the repository root.

## Technology stack

| Area | Technology |
|---|---|
| Language | TypeScript (run directly by Node via type stripping for the backend and verification scripts) |
| Frontend | Vite 5, three.js, plain DOM UI (no UI framework) |
| Backend | Node.js HTTP server with injected dependencies; `@anthropic-ai/sdk` is the only runtime npm dependency |
| Auth and storage | Supabase Auth and PostgreSQL with Row Level Security (SQL migrations in `backend/supabase/migrations/`) |
| AI providers | Gemini, OpenAI, Anthropic, and a deterministic mock provider |
| Mobile | Capacitor 6 Android wrapper |
| Hosting configuration | Vercel (`vercel.json`), Render (`render.yaml`), Fly.io (`fly.toml`), `Dockerfile` |

## Repository structure

```
src/
  engine/     construction data and logic (framework-agnostic); see src/engine/README.md
  scene/      three.js rendering, camera, placement, manipulation handles
  ui/         workspace chrome: panels, ribbon, command bar, voice, auth dialog
  assets/     glTF furniture models and thumbnails
backend/      Node backend: auth, projects, AI relay; see backend/README.md
  supabase/   SQL migrations
  integration/  opt-in tests against real infrastructure
android/      Capacitor Android project
scripts/      asset generation, Vercel build filter, browser checks
public/       icons, web manifest
DEPLOYMENT.md   Supabase, Render/Fly.io and Vercel deployment guide
```

Most engine modules carry their own README (for example `src/engine/ai/README.md`, `src/engine/elements/README.md`, `src/engine/project/README.md`, `src/engine/architect/README.md`).

## Setup

Requirements: Node.js 22.18 or newer (the backend's `engines` field; the checks in this README were run on Node 22) and npm.

```bash
git clone https://github.com/mohammedsalikps/i-am-architect.git
cd i-am-architect
npm ci

cd backend
npm ci
cd ..
```

## Environment configuration

Copy the templates and fill in your own values. Never commit a real `.env` file; `.gitignore` already excludes them.

**Frontend (`.env.example` → `.env`)**

| Variable | Purpose |
|---|---|
| `VITE_AI_BACKEND_URL` | Base URL of the backend. Not a secret. Defaults to `http://localhost:8787` locally; required (and must be `https://`) for a hosted build. |
| `OPENAI_API_KEY` | Listed for reference only; nothing at the root reads it. Secrets belong in `backend/.env`. |

**Backend (`backend/.env.example` → `backend/.env`)**

| Variable | Purpose |
|---|---|
| `AI_PROVIDER` | `openai`, `gemini` or `anthropic` |
| `GEMINI_API_KEY` / `OPENAI_API_KEY` / `ANTHROPIC_API_KEY` | Key for the chosen provider only |
| `ANTHROPIC_MODEL`, `ANTHROPIC_EFFORT` | Optional, Anthropic provider only |
| `PORT` | Optional; defaults to 8787 |
| `FRONTEND_ORIGIN` | Comma-separated exact origins allowed by CORS |
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Supabase project URL and anon/publishable key |
| `LOCAL_AUTH` | Set to `memory` for local development without Supabase (refused in production) |
| `NODE_ENV` | Set to `production` by the Dockerfile |

`backend/.env.integration.example` documents the additional variables used only by the opt-in integration and deployed smoke tests.

## Usage

Local development without any external account, using the keyless mock backend (in-memory accounts and projects, deterministic mock AI):

```bash
# terminal 1
cd backend
npm run mock

# terminal 2
npm run dev
```

Open the URL Vite prints, create an account in the app, and start a project.

To run against real services instead, configure `backend/.env` as above and use `npm start` (or `npm run dev`) in `backend/`. See `backend/README.md`.

Production build of the frontend:

```bash
npm run build      # tsc --noEmit && vite build, output in dist/
npm run preview
```

## Verification and testing

The project uses plain Node-runnable `verify.ts` scripts rather than a test framework. No verification script makes a real network call.

```bash
npm run build              # type-check and bundle the frontend
npm run verify             # engine, scene and UI verification scripts

cd backend
npm run verify             # server, auth and persistence against test doubles
```

Additional checks that are **not** part of the commands above and need extra setup:

- `npm run test:integration` and `npm run test:deployed` in `backend/` run against a real, non-production Supabase project and a deployed stack (see `DEPLOYMENT.md`).
- `scripts/browser-checks/` holds headless-Chrome checks against the local mock stack and a manual voice test procedure (see its README).

## Deployment

`DEPLOYMENT.md` is the full guide. In summary:

1. Create a Supabase project and run the migrations in `backend/supabase/migrations/`.
2. Deploy the backend container (`Dockerfile`, build context is the repository root) to Render (`render.yaml`, the current staging plan) or Fly.io (`fly.toml`), supplying secrets through the host.
3. Deploy the frontend to Vercel (`vercel.json`) with `VITE_AI_BACKEND_URL` set to the backend's `https://` URL.
4. Set the backend's `FRONTEND_ORIGIN` to the exact frontend origin and configure the Supabase Auth URL settings.
5. Optionally run the deployed smoke tests.

## Roadmap

No formal roadmap is published. The following feature branches exist on the remote and indicate areas of ongoing work; their contents are not described here:

- `feature/architect-conversation-mvp`
- `feature/house-request-builds`
- `feature/pro-workspace`
- `feature/voice-construction-loop`
- `feature/whole-house-ai-plan`

Known documentation gap: parts of `backend/README.md`, `src/engine/ai/README.md` and the diagram at the top of `DEPLOYMENT.md` describe only the OpenAI and Gemini providers, while the code and `render.yaml` also include an Anthropic provider.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

No license has been chosen yet; all rights reserved by the author until one is added.
