# Deployment

How to run i am Architect outside localhost: a real Supabase project for
accounts and projects, the backend on Render (staging - Fly.io stays a
documented alternative), the frontend on Vercel. No credential appears
anywhere in this repository - every value below is something you paste into
a dashboard, a gitignored `.env` file, or a host's secret store.

```
Browser ──HTTPS──▶ Frontend (Vercel, static files)
   │
   └──HTTPS, Bearer <user token>──▶ Backend (Render or Fly.io, Node container) ──▶ Supabase (Auth + PostgreSQL, RLS)
                                          └──▶ AI_PROVIDER selects one:
                                                 Anthropic / Claude (ANTHROPIC_API_KEY, server-side only) - staging (render.yaml)
                                                 Gemini (GEMINI_API_KEY, server-side only) - staging rollback
                                                 OpenAI (OPENAI_API_KEY, server-side only)
```

The browser holds only the signed-in user's own session tokens and the
backend's URL. The Supabase keys and the AI provider's key (Anthropic,
Gemini or OpenAI) live on the backend host only.

## Environments

| | Local (mock) | Local (real) | Staging | Production |
|---|---|---|---|---|
| Backend | `npm run mock` | `npm start` in `backend/` | Render web service `iarchitect-backend-staging` (or a Fly.io app) | a separate service |
| Accounts & projects | in memory | a **staging** Supabase project | the **staging** Supabase project | a separate **production** Supabase project |
| AI | MockAIProvider (no key) | Gemini, OpenAI or Anthropic (`AI_PROVIDER`) | Anthropic (set in `render.yaml`; Gemini kept as rollback) | Gemini, OpenAI or Anthropic |
| Frontend | `npm run dev` | `npm run dev` | a Vercel project, e.g. `iarchitect-staging` | a separate Vercel project (or domain) |

Keep staging and production fully separate: separate Supabase projects,
separate backend apps, separate secrets. The real-infrastructure tests only
ever run against staging, and refuse to run unless you confirm that.

## 1. Create the Supabase project (staging)

1. At https://supabase.com, create a project named e.g. `iarchitect-staging`.
   Pick a strong database password and store it in your password manager -
   the app never needs it. Note the **region** you pick: the backend should
   run near it (step 2 of the hosted deployment).
2. **Authentication → Providers → Email**: enabled.
3. **Authentication → Sign In / Providers → Email → Confirm email**:
   - production: keep **on** (new accounts confirm by email);
   - staging: either keep it on and create test accounts in the dashboard
     with **Auto Confirm User** (step 4), or turn it off for staging only.
     Never weaken the production project. Supabase's built-in email sender
     allows only a few messages per hour - configure your own SMTP
     provider before relying on sign-up emails.
4. **Authentication → Users → Add user → Create new user**, with **Auto
   Confirm User**, twice: test users A and B for the real-infrastructure
   tests. Use addresses you control and passwords used nowhere else.

(The Auth **URL Configuration** - Site URL and redirect URLs - is set once
the frontend URL is known: step 8 of the hosted deployment.)

### Run the migrations

In **SQL Editor → New query**, run each file in
`backend/supabase/migrations/` in filename order - paste the whole file,
run it, then the next:

1. `20260910000000_create_projects.sql` - the table, trigger, RLS policies
   and grants;
2. `20260911000000_projects_document_check.sql` - replaces the document
   constraint so a document missing `version`, `objects` or `assemblies`
   is refused (the first version let a missing key through, because a CHECK
   that evaluates to NULL passes). One atomic, idempotent statement: if the
   tightened constraint is already live it changes nothing.

(Or, with the Supabase CLI: `supabase link --project-ref <ref>` then
`supabase db push` from `backend/`, which applies them in order.) Both are
safe to run again.

### Verify the database

Run `backend/supabase/verify_projects.sql` (read-only) in the SQL editor.
Expected:

1. `projects` with `rls_enabled = true`;
2. columns `id, user_id, name, document, object_count, assembly_count,
   created_at, updated_at` (the two counts generated);
3. four policies - `Users read/create/update/delete their own projects` -
   for `{authenticated}`, on `auth.uid() = user_id`;
4. constraints: primary key, `user_id` → `auth.users`, `projects_name_check`,
   `projects_document_check`;
5. trigger `projects_stamp`;
6. grants: `authenticated` has `DELETE, INSERT, SELECT, UPDATE`; `anon` has
   none;
7. no rows (no stored project breaks the document envelope);
8. `projects_document_check` with `tightened = true`.

If the SQL editor answers a migration with a generic dashboard error such as
"Backend error! Retry your query", don't assume it failed: that message comes
from the dashboard, not from PostgreSQL (a real failure shows a PostgreSQL
error code). Run `verify_projects.sql` and read checks 4 and 8 - they show
whether the migration is live.

### Rows that break the document envelope

`20260911000000_projects_document_check.sql` refuses to tighten the
constraint while any stored project breaks the envelope (a JSON object with a
numeric `version`, an `objects` array and an `assemblies` array). It changes
and deletes nothing, and names up to 20 such rows; check 7 of
`verify_projects.sql` lists them all. The app itself never writes such a
document (the backend validates every save), so a row like that was written
directly through the database. Handle each row by what it is:

- **Integration-test data** - its `name` starts with `[integration ` AND its
  `user_id` is one of the two integration test users (Authentication →
  Users). Only then may it be deleted:
  ```sql
  delete from public.projects
  where id = '<the row id>'
    and name like '[integration %'
    and user_id in ('<test user A id>', '<test user B id>');
  ```
- **Anything else is real user data - never delete it.** If only the
  envelope is incomplete, restore the missing key without touching the rest
  of the document, for example a missing version:
  ```sql
  update public.projects
  set document = jsonb_set(document, '{version}', '1'::jsonb)
  where id = '<the row id>' and document -> 'version' is null;
  ```
  (`'{objects}', '[]'` and `'{assemblies}', '[]'` for the others - an empty
  list only if the document genuinely has none). If the document is not
  recoverable, export it (`select document from public.projects where id =
  ...`) and resolve it with its owner before changing anything.

Then run the migration again.

### Keys

**Project Settings → API**: the **Project URL** and the **anon /
publishable** key are what the backend needs. Never copy the service-role /
secret key anywhere - the backend refuses to start with one.

## 2. Configure and test locally against staging

```bash
cd backend
cp .env.example .env          # AI_PROVIDER, its key (GEMINI_API_KEY, OPENAI_API_KEY or ANTHROPIC_API_KEY), SUPABASE_URL, SUPABASE_ANON_KEY
npm start
```

In another terminal, at the repo root: `npm run dev`, and open
http://localhost:5173.

### Real infrastructure tests

```bash
cd backend
cp .env.integration.example .env.integration   # staging URL + anon key, project ref, "yes", users A and B
npm run test:integration
```

`test:integration` runs the real backend code locally against the real
staging project: real sign-in, refresh and sign-out; the anon key alone
reaching nothing; the complete house saved, listed, reopened and compared,
edited and saved again, then deleted; user B unable to list, open, modify
or delete user A's project - through the backend **and** directly through
PostgREST with B's own token; and the database's own rules (owner and
`created_at` immutable, invalid documents refused). It only creates and
deletes projects owned by the two test users, named `[integration …]`.

These tests are **not** part of `npm run verify` - that stays deterministic
and credential-free, so CI never depends on anyone's Supabase account.

## 3. Hosted deployment, in order

> Staging now runs its backend on **Render** - see "4. Render staging",
> which reuses steps 5-9 below. The Fly.io steps in this section stay valid
> as an alternative host (`fly.toml` is kept).

The backend URL is baked into the frontend at build time, and the backend
only accepts the frontend's exact origin - so each side needs the other's
URL. Choosing both names first makes both URLs known before anything is
created.

### Step 1 - Choose the Fly.io and Vercel names

| | Name (example) | URL it gives |
|---|---|---|
| Fly.io app (backend) | `iarchitect-backend-staging` | `https://iarchitect-backend-staging.fly.dev` |
| Vercel project (frontend) | `iarchitect-staging` | `https://iarchitect-staging.vercel.app` |

Fly app names are global - if yours is taken, pick another and put it in
`fly.toml`'s `app = ...`. A Vercel project's production domain is normally
`https://<project>.vercel.app`; Vercel adds a suffix when that domain is
taken, so the frontend URL is only final in step 5.

### Step 2 - Determine the Supabase staging region

The backend checks every request's token with Supabase and reads and writes
projects there, so it should run in the Fly.io region nearest the database.
Find the region in **Supabase → Project Settings → General**, and set
`fly.toml`'s `primary_region` accordingly:

| Supabase (AWS) region | Fly.io region |
|---|---|
| `us-east-1` N. Virginia | `iad` |
| `us-east-2` Ohio | `ord` |
| `us-west-1` N. California, `us-west-2` Oregon | `sjc` |
| `ca-central-1` Canada | `yyz` |
| `sa-east-1` São Paulo | `gru` |
| `eu-west-1` Ireland, `eu-west-2` London | `lhr` |
| `eu-west-3` Paris | `cdg` |
| `eu-central-1` Frankfurt, `eu-central-2` Zurich | `fra` |
| `eu-north-1` Stockholm | `arn` |
| `ap-south-1` Mumbai | `bom` |
| `ap-southeast-1` Singapore | `sin` |
| `ap-southeast-2` Sydney | `syd` |
| `ap-northeast-1` Tokyo, `ap-northeast-2` Seoul | `nrt` |

(`fly platform regions` lists Fly's current regions.)

### Step 3 - Configure Fly.io

```bash
# once: install flyctl (https://fly.io/docs/flyctl/install/) and sign in
fly auth login

# create the app (no deployment yet) - the name from step 1, as in fly.toml
fly apps create iarchitect-backend-staging

# secrets - you type these; Fly stores them encrypted, never in the repo.
# --stage stores them without starting anything yet. AI_PROVIDER is not a
# secret, but fly secrets set works fine for it too - or set it as a
# regular Fly env var. This example uses Gemini; for OpenAI instead, set
# AI_PROVIDER=openai and OPENAI_API_KEY=... in place of the two GEMINI_* lines.
fly secrets set --stage -a iarchitect-backend-staging \
  AI_PROVIDER=gemini \
  GEMINI_API_KEY=... \
  SUPABASE_URL=https://<ref>.supabase.co \
  SUPABASE_ANON_KEY=... \
  FRONTEND_ORIGIN=https://iarchitect-staging.vercel.app
```

`FRONTEND_ORIGIN` is the frontend URL planned in step 1; step 7 corrects it
if Vercel assigns a different one.

### Step 4 - Deploy the backend

```bash
fly deploy
curl https://iarchitect-backend-staging.fly.dev/health     # {"status":"ok"}
fly logs
```

`Dockerfile` (repo root - the backend imports the shared engine in
`src/engine/`) builds the backend with Node 24, which runs the TypeScript
directly: no build step, no runtime dependencies, no secret in the image
(`.dockerignore` keeps every `.env` file out of the upload). `fly.toml`
forces HTTPS, sets `NODE_ENV=production`, and checks `/health` every 30 s.

### Step 5 - Obtain and confirm the frontend URL

Create the Vercel project - preferably by importing the GitHub repository
(**Vercel → Add New → Project → Import** `i-am-architect`), which uploads only
committed files. Name it as chosen in step 1 and, on the configuration screen,
**before** the first deployment, do step 6. (Or with the CLI: `vercel login`,
then `vercel link` in the repo root, which creates the project without
deploying; `.vercelignore` keeps `backend/`, every `.env` file and other
local-only files out of any CLI upload.)

Read the project's production domain in **Settings → Domains** - that exact
URL is the frontend origin.

### Step 6 - Configure Vercel

Add ONE environment variable, for **both Production and Preview**:

| Variable | Value | Environments |
|---|---|---|
| `VITE_AI_BACKEND_URL` | `https://iarchitect-backend-staging.fly.dev` | Production **and** Preview |

(CLI: `vercel env add VITE_AI_BACKEND_URL production`, then
`vercel env add VITE_AI_BACKEND_URL preview`.) It is not a secret - the
browser must know where the backend is. It is read at **build** time:
changing it takes a new deployment.

Every Vercel build - Production and Preview - runs the same checks, so a
build fails if the variable is missing or isn't `https://`. That is
deliberate: a deployment can never quietly point at localhost. The
production build's Content-Security-Policy allows network requests only to
the site itself and this backend.

Then deploy production: from the import screen, or `vercel deploy --prod`
(CLI). `vercel.json` sets `npm ci` + `npm run build`, the `dist` output, and
security headers.

**Preview deployments** are served from other URLs (one per branch or
commit). The backend accepts only the exact origins in `FRONTEND_ORIGIN`, so
a preview's requests are refused (403) - by design. To try one preview
against the staging backend, add that preview's exact URL to
`FRONTEND_ORIGIN` (comma-separated) and remove it afterwards - never a
wildcard.

### Step 7 - Set the backend's exact FRONTEND_ORIGIN

If the production URL from step 5 differs from the one planned in step 1:

```bash
fly secrets set -a iarchitect-backend-staging FRONTEND_ORIGIN=https://<the exact production URL>
```

(Setting a secret restarts the backend with it.) The value is an exact
origin: `https://`, the host, no path, no trailing slash.

### Step 8 - Configure the Supabase Auth URL settings

**Supabase → Authentication → URL Configuration**:

- **Site URL**: the exact frontend production URL;
- **Redirect URLs**: the same URL.

Confirmation emails then link back to the deployed app instead of the
default local address.

### Step 9 - Run the deployed smoke tests

```bash
cd backend
# add DEPLOYED_BACKEND_URL and DEPLOYED_FRONTEND_URL to .env.integration
npm run test:deployed                  # add DEPLOYED_RUN_AI=yes for one real AI request (whichever provider is configured)
```

It checks HTTPS and the health endpoint, CORS (the frontend allowed by
name, other origins refused), that signed-out project and AI requests are
refused, the frontend's CSP and that nothing it serves contains a secret, a
project round trip and two-user isolation on the deployed backend, the AI
path with undo/redo, and sign-out.

Then use the deployed site itself: sign in, build, save, reload, open, edit,
undo/redo, AI, save, sign out, sign back in, open, delete.

## 4. Render staging (current plan)

Staging runs the backend as a **Render Web Service** with the **Docker**
runtime, built from the GitHub repository. `render.yaml` (a Render
Blueprint) records the whole service; creating the same service by hand in
the dashboard works too.

| Setting | Value |
|---|---|
| Service type | Web Service, runtime **Docker** |
| Source | GitHub `mohammedsalikps/i-am-architect`, branch `master` |
| Build | `./Dockerfile`, context = repository root (the backend imports `src/engine/`). No build or start command: the image's `CMD` runs `node backend/src/server.ts`. `.dockerignore` keeps every `.env` file out of the build. |
| Region | **Singapore** - Render's region closest to the staging Supabase project (Sydney, `ap-southeast-2`); Render has no Sydney region |
| Health check path | `/health` - answers `{"status":"ok"}` and nothing else |
| Instance | Free for staging (see "Free instances" below) |

**Port.** The server listens on the port in `PORT`, on all network
interfaces. Render sets `PORT` (10000) and sends its HTTPS traffic there -
don't set `PORT` yourself. The image's `PORT=8787` is only the default for
other hosts and local runs. `NODE_ENV=production` comes from the image.

**Environment variables** - set in Render → the service → **Environment**,
where Render stores them encrypted. `render.yaml` sets `AI_PROVIDER` and
`ANTHROPIC_MODEL` to plain (non-secret) values; every other variable below
is only named (`sync: false`, no value), so applying the Blueprint asks for
each:

| Variable | Value |
|---|---|
| `AI_PROVIDER` | `anthropic` (set in `render.yaml` - staging uses Claude) |
| `ANTHROPIC_MODEL` | `claude-sonnet-5-5` (set in `render.yaml`; also the code's default) |
| `ANTHROPIC_API_KEY` | the backend's Anthropic API key (secret) - a regular key from the Claude Console, never an Admin key |
| `GEMINI_API_KEY` | the backend's Gemini key (secret) - kept for rolling back to Gemini; free to create at https://aistudio.google.com/apikey |
| `SUPABASE_URL` | `https://<ref>.supabase.co` (the staging project) |
| `SUPABASE_ANON_KEY` | the staging anon/publishable key - never the service-role/secret key (the server refuses it) |
| `FRONTEND_ORIGIN` | the exact Vercel production URL, e.g. `https://iarchitect-staging.vercel.app` - explicit origins, never a wildcard |

To use OpenAI on Render instead, change `AI_PROVIDER` to `openai` and add
an `OPENAI_API_KEY` variable by hand in Render → Environment -
`render.yaml` doesn't declare one, but `OpenAIProvider` is unchanged and
fully supported (see `src/engine/ai/providers/`).

Claude (Anthropic) is staging's provider. Optional: `ANTHROPIC_MODEL`
(default `claude-sonnet-5-5`) and `ANTHROPIC_EFFORT` (`low`, `medium` -
the default - `high`, `xhigh`, `max`). The startup log reads `AI provider:
anthropic (<model>, effort <effort>).`, and every answered AI request logs
one `{"event":"ai.anthropic", ...}` line with the model that served it and
Anthropic's request id - never the instruction or the answer. To roll back
to Gemini, set `AI_PROVIDER` to `gemini` (in Render → Environment for an
immediate switch, and in `render.yaml` so a Blueprint sync keeps it).

**HTTPS and CORS.** `https://<service>.onrender.com` is HTTPS, and Render
redirects plain HTTP. The frontend (Vercel) and the backend (Render) are
different origins: the backend answers browser requests only from the exact
origins in `FRONTEND_ORIGIN` - 403 for any other, Vercel Preview URLs
included.

**Deployment order**

1. Names: Render service `iarchitect-backend-staging` →
   `https://iarchitect-backend-staging.onrender.com` (Render adds a suffix
   if the name is taken - use the URL it shows); Vercel project
   `iarchitect-staging`.
2. Push the commits to GitHub - Render builds from the repository.
3. Render → **New → Blueprint** → the repository (it reads `render.yaml`,
   including `AI_PROVIDER=gemini`) - or **New → Web Service** with the
   settings above. Enter the four remaining environment variables;
   `FRONTEND_ORIGIN` = the planned Vercel URL.
4. Deploy, then check `https://<service>.onrender.com/health` →
   `{"status":"ok"}`, and Render → **Logs** (one JSON line per request).
5. Vercel - section 3, steps 5 and 6, with `VITE_AI_BACKEND_URL` =
   `https://<service>.onrender.com` for Production and Preview.
6. If Vercel's production URL differs from the planned one, update
   `FRONTEND_ORIGIN` in Render → Environment (saving redeploys).
7. Supabase Auth URL settings - section 3, step 8.
8. Deployed smoke tests - section 3, step 9, with
   `DEPLOYED_BACKEND_URL=https://<service>.onrender.com`.

**Release order: backend first.** The backend validates every saved
project with the same engine code as the browser
(`src/engine/project/projectDocument.ts`). When a release adds a field
to the document - roofs gained a `style` parameter (flat / mono-pitch /
gable) - an older backend refuses projects that use it. The reverse is
safe: a newer backend reads older documents (a roof saved without a style
opens as a gable). Render and Vercel both deploy every commit on
`master`, so such a release goes out in two commits:

1. Merge to `master` with **`[backend-first]`** in the merge commit's
   subject line (its first line - the marker anywhere else is ignored).
   Render deploys it; Vercel's ignored-build step
   (`vercel.json` `ignoreCommand` → `scripts/vercel-ignore-build.mjs`)
   skips the frontend build for that commit.
2. Wait until the backend runs it: `GET /health` answers with an
   `X-Release` header - the first 12 characters of the deployed commit
   (Render's `RENDER_GIT_COMMIT`):

   ```bash
   curl -sI https://iarchitect-backend-staging.onrender.com/health
   ```

3. Then push the next commit to `master` (without the marker) - Vercel
   builds and publishes the frontend.

**Rolling back.** Vercel: promote the previous Production deployment
(Vercel → the project → Deployments → … → Promote to Production) -
instant, no rebuild. Render: the service → Events → an earlier deploy →
Rollback. Roll the frontend back first, then the backend, so an older
backend never meets a newer frontend. Or `git revert` the merge on
`master`, which redeploys both. Projects saved in the meantime keep any
roof `style`, which an older backend refuses - roll back the backend only
if no such projects need saving.

**Free instances** sleep after 15 minutes without traffic; the first
request after that waits while the service starts again (up to about a
minute). The app's own requests time out sooner (15-30 s), so that first
request can fail - retry, or use a paid instance for demos.

## Release log

Newest first. Each release's commit is the one on `master` that both
services deployed: Vercel's Production deployment of it, and `GET /health`
answering with its first 12 characters in `X-Release`.

| Date | Release (master) | Backend (Render) | Frontend (Vercel) | Notes |
|---|---|---|---|---|
| 2026-10-15 | the merge that added this row | same commit | same commit | Workspace redesign: a compact application bar (File / Edit / View / Build menus, project, Undo / Redo / Save, theme, an avatar account menu), slim category tabs over a foldable tool palette, a folding and resizable project browser, inspector and records dock, and the EAVARA Architect in a drawer opened from a round button - the viewport takes what the closed panels give up; panels fit the window and, below 900 px, draw over the viewport. Also the inspector's summary counting furniture (`299b2a2`). Frontend only, no document change - both services deploy together. |
| 2026-10-14 | `ebe2016` | `ebe2016` (`X-Release: ebe20160615c`) | `ebe2016` (Production) | Interior Explore: walk through a project's rooms at eye height (1.6 m above the floor) - a room navigator, Fit room, Exit interior / Esc back to the exterior view. A view only: roofs are hidden through the eye-button visibility and restored on leaving; no document change - both services deploy together. |
| 2026-10-14 | `a4c58b5` | `a4c58b5` (`X-Release: a4c58b5f458b`) | `a4c58b5` (Production) | The companion's header says "Waiting" (not "Thinking") while a signed-out AI request waits on the sign-in dialog. No document change - both services deploy together. |
| 2026-10-14 | `c34c174` | `c34c174` (`X-Release: c34c174290d6`) | `c34c174` (Production) | Production CSP fix: `connect-src` allows `data:`, so the inlined glTF furniture models load on the hosted site (they had fallen back to placeholder boxes). |
| 2026-10-14 | `5cb2c21` | `a3b7643` first - merge of `feature/pro-workspace` with `[backend-first]`; `X-Release: a3b7643ba9bc` confirmed before the frontend went out - then `5cb2c21` | `5cb2c21` (Production) | Architect MVP: pro workspace, plumbing, light/dark theme, interruptible companion, coordinates/grid/dimensions, modern house generation. Saved projects gain a roof `style` (older backends refuse it). |

## Reference

### Backend environment (Render or Fly.io)

| Variable | Where | Example | Notes |
|---|---|---|---|
| `AI_PROVIDER` | host env var (plain, non-secret) | `anthropic` | `gemini`, `openai` or `anthropic`; defaults to `openai` if unset. `render.yaml` sets `anthropic` for staging. |
| `GEMINI_API_KEY` | host secret (Render Environment / Fly secret) | - | Secret. Backend only. Required when `AI_PROVIDER=gemini`. Free to create at https://aistudio.google.com/apikey. |
| `OPENAI_API_KEY` | host secret (Render Environment / Fly secret) | - | Secret. Backend only. Required when `AI_PROVIDER=openai`. Set a monthly spend limit on its OpenAI project - any signed-in user can use the AI. |
| `ANTHROPIC_API_KEY` | host secret (Render Environment / Fly secret) | - | Secret. Backend only. Required when `AI_PROVIDER=anthropic`. A regular API key - an Admin key is refused. Set a spend limit on its Claude Console workspace - any signed-in user can use the AI. |
| `ANTHROPIC_MODEL` | host env var (plain) | `claude-sonnet-5-5` | Optional, `AI_PROVIDER=anthropic` only. Defaults to `claude-sonnet-5-5`; `claude-opus-5-5` is the slower, pricier alternative. |
| `ANTHROPIC_EFFORT` | host env var (plain) | `medium` | Optional, `AI_PROVIDER=anthropic` only. `low`, `medium` (default), `high`, `xhigh` or `max`. Lower is faster - try `low` if AI requests time out. |
| `SUPABASE_URL` | host secret | `https://abcdefgh.supabase.co` | |
| `SUPABASE_ANON_KEY` | host secret | - | The anon/publishable key. A service-role/secret key is refused. |
| `FRONTEND_ORIGIN` | host secret | `https://iarchitect-staging.vercel.app` | Comma-separated exact origins allowed by CORS. No wildcards, no paths; non-local origins must be https. |
| `NODE_ENV` | Dockerfile (and `fly.toml`) | `production` | In production, `LOCAL_AUTH=memory` is refused. |
| `PORT` | set by Render (10000); `fly.toml` / Dockerfile default `8787` | - | The server listens on it, on all interfaces. |
| `LOCAL_AUTH` | local only | `memory` | In-memory accounts for development. Never on a host. |

Never on Render, Fly.io, Vercel or anywhere else: the Supabase
service-role/secret key or the database password.

### Frontend environment (Vercel)

Only `VITE_AI_BACKEND_URL`, for Production and Preview (step 6). Never the
OpenAI key, anything Supabase, or `FRONTEND_ORIGIN`.

### Logs

The host's logs (Render → **Logs**, or `fly logs`) show one JSON line per request - time, method, route (project
ids replaced by `:id`), operation (`projects.save`, `auth.signin`,
`ai.interpret`...), status, duration, whether the caller was signed in
(`user` / `none` / `invalid` / `unverified`), and a short failure reason.
Never a token, password, email address, or document. Failures of Supabase
or the AI provider (Gemini, OpenAI or Anthropic) are logged by error name and message.

### CORS and HTTPS

- The backend answers browser requests only from `FRONTEND_ORIGIN`'s exact
  origins; any other `Origin` gets **403** before routing, authentication or
  storage. Requests with no `Origin` (health checks, `curl`) are not browser
  requests and still need a valid token for anything but `/health`.
- Render, Fly.io (`force_https`) and Vercel serve HTTPS and redirect plain
  HTTP. The backend adds `Strict-Transport-Security` when the host reports
  HTTPS (`X-Forwarded-Proto: https`).
- Every API response is `Cache-Control: no-store`.

## Local development

- `npm run mock` in `backend/` + `npm run dev` - no keys, no Supabase:
  in-memory accounts (create one in the app) and the keyword-matching mock
  AI.
- `npm start` in `backend/` with `backend/.env` - real Gemini, OpenAI or Anthropic
  (`AI_PROVIDER`), and either the staging Supabase project or
  `LOCAL_AUTH=memory`.
- `npm run verify` (root) and `npm run verify` (backend) - the
  deterministic suites. `npm run build` - the production bundle.

## Secrets - never commit

`.env`, `.env.local`, `.env.integration`, any `.env.*` other than the
`*.example` templates (all gitignored), Supabase service-role/secret keys,
Gemini, OpenAI or Anthropic keys, database passwords, access tokens. Before a commit, scan the
staged changes (`git diff --cached`) for key-shaped strings. The
production bundle is checked by `npm run test:deployed`. `.dockerignore`
(the Docker build on Render or Fly.io) and `.vercelignore` (Vercel CLI) keep
local secret files out of hosting uploads, and `render.yaml` names its
variables without values.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Backend exits at start: "No account storage is configured" | `SUPABASE_URL`/`SUPABASE_ANON_KEY` not set on the host (Render → Environment, or Fly secrets). |
| On Render, the first request after a quiet spell is slow or times out | A free instance was asleep (15 minutes idle) and is starting - retry, or use a paid instance. |
| "SUPABASE_ANON_KEY holds a service-role (secret) key" | The wrong key was copied - use the anon/publishable one. |
| Vercel build fails: "Set VITE_AI_BACKEND_URL … for the preview environment" | The variable is set for Production only - add it for Preview too (step 6). |
| Browser console: CORS error, backend log `origin not allowed` | `FRONTEND_ORIGIN` doesn't list the exact frontend origin (scheme, host, port, no trailing path) - or it's a Preview URL (by design). |
| Sign-in says "Confirm your email address first" | Email confirmation is on and the account isn't confirmed - confirm it, or create it with Auto Confirm (staging). |
| Save/Open say "temporarily unavailable" (503) | The backend can't reach Supabase - check the project is running (free projects pause when idle). |
| AI says "Backend request failed with status 502" | The configured provider (Gemini, OpenAI or Anthropic) refused or failed - check `AI_PROVIDER`, its key, and the account's quota. |
| Sign-in, refresh or AI answer 502 "The sign-in service sent a malformed user/session" | Something at `SUPABASE_URL` answered HTTP 200 with a body that isn't a Supabase Auth user/session - Supabase Auth itself refuses bad tokens with 4xx, which the backend reports as 401. The usual cause is a Supabase **dashboard** link (`supabase.com/dashboard/project/…`) in `SUPABASE_URL`: the dashboard answers every request with a 200 web page. The backend now refuses to start with a dashboard link, or a `*.supabase.co` URL with a path. `GET /health/auth` answers 503 `unexpected-answer` in this state; the backend log line "Sign-in service answered: …" says what answered (status, media type, body kind, redirect, whether `SUPABASE_URL` has a path, which session fields - user id included - were present, and a `category:` such as `not-supabase-auth` or `missing-user-fields`) - never values. Locally, `cd backend && npm run check:supabase` runs the same checks against the settings in `backend/.env`. Compare `SUPABASE_URL` with Supabase → Project Settings → API → Project URL. |
| Backend exits at start: "Missing GEMINI_API_KEY" / "Missing OPENAI_API_KEY" / "Missing ANTHROPIC_API_KEY" | `AI_PROVIDER` names a provider whose key isn't set on the host - set that key, or switch `AI_PROVIDER` to the one you did set. |
