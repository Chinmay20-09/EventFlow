# EventFlow

EventFlow is a crowd-flow decision-support system for large events. It models a venue and its surrounding environment as a graph, simulates how crowds move through it, detects and forecasts congestion, generates candidate mitigation strategies, tests each one in a sandbox, and hands the ranked results to an operator for approval.

Nothing changes in the live environment without an operator approving it.

---

## Running locally

From the repository root, run:

```bash
npm install
npm run dev
```

This starts the Vite frontend at <http://localhost:5173> and the FastAPI backend at <http://localhost:8000>. Frontend requests to `/api` are proxied to the backend. The login screen checks backend health and authenticates through the backend API.

The backend requires `backend/.venv` with `backend/requirements.txt` installed and a configured `backend/.env` (copy `backend/.env.example` and set `DATABASE_URL` to a reachable PostgreSQL database). Set `API_PORT` before `npm run dev` to use a different backend port; the Vite proxy follows that setting.

## Environment and API keys

The repository root `.env` (git-ignored) is the one place for shared keys and service URLs:

```bash
cp .env.example .env      # then fill in the values you use
npm run env:sync          # copies the shared keys into the frontend
```

`npm run env:sync` writes each shared key into the file the app reads at startup
(`frontend-ideal/.env.local`), so a key such as `GOOGLE_MAPS_API_KEY` only has to be added once:

| Root `.env` key | Where it lands |
| --- | --- |
| `GOOGLE_MAPS_API_KEY`, `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | `frontend-ideal/.env.local` |
| `TOMTOM_API_KEY`, `ORCHESTRATOR_URL`, `ORCHESTRATOR_TOKEN`, `EVENTFLOW_WS_URL` | `frontend-ideal/.env.local` |
| `EVENTFLOW_DATA_DIR` | `frontend-ideal/.env.local` (development only) |

- It also runs automatically at the start of `npm run dev` and `npm run test`, and as `predev`
  for `cd frontend-ideal && npm run dev`.
- Only keys with a real value are copied: an empty or missing key in the root `.env` never
  overwrites a value set in an app's own `.env.local`, and comments and app-specific lines are kept.
  Re-running reports `unchanged`.
- Values are never printed, and all three files are git-ignored (`.env*`) — no key is committed.
- The root Vite app reads the root `.env` directly. Only `VITE_`-prefixed variables reach browser
  code, so keep tokens like `ORCHESTRATOR_TOKEN` unprefixed and server-side.
- To share another key, add its name to `SHARED_KEYS` in `scripts/sync-env.mjs`.

## Testing frontend-ideal (`npm run test`)

`frontend-ideal/` is the Next.js EventFlow app with its own local JSON-store authentication
(scrypt hashes, httpOnly session cookie, owner/administrator roles). From the repository root:

```bash
npm run test
```

That single command:

1. seeds an idempotent **local development administrator** into `frontend-ideal/.eventflow-local/`
   (reusing the app's own account model and password hashing; it refuses to run with `NODE_ENV=production`),
2. starts `frontend-ideal` (dev server) at <http://127.0.0.1:3000> — reusing an already running
   instance instead of racing a second one,
3. waits for real readiness by polling the app (no fixed sleeps),
4. verifies the running application: login page, API routes, the administrator login, admin-area
   access, rejected unauthorized access, rejected wrong password, and logout,
5. runs the existing automated tests (root `vitest` suite, frontend-ideal `node:test` unit tests,
   and the frontend-ideal API integration suite when no dev server is already running),
6. leaves the app running and prints the URL.

```
  URL        http://127.0.0.1:3000
  Login      admin / admin123   (local development only)
  Stop it    npm run test:stop
```

`admin / admin123` exists **only** in the local development store created by the seed. Production
authentication is unchanged: no credentials are hardcoded in application code, no authorization
check is weakened, and the seed refuses to run in production. Override the credentials for a run
with `TEST_ADMIN_USERNAME` / `TEST_ADMIN_PASSWORD`.

| Command | What it does |
| --- | --- |
| `npm run test` | launch + verify frontend-ideal, run every existing test suite, keep the app running |
| `npm run test -- --fast` | same, but skip the frontend-ideal API integration suite |
| `npm run test -- --foreground` | run the dev server in the foreground (Ctrl+C stops it) |
| `npm run test -- --restart` | restart the dev server instead of reusing a running one |
| `npm run test:stop` | stop the dev server that `npm run test` started |
| `npm run test:unit` | only the root Vitest suite (Vite command center + engine) |

The app's own suites stay available: `cd frontend-ideal && npm test` (map-lock unit tests) and
`npm run test:api` (full API/auth contract suite).

Note: the API integration suite starts its own dev server for `frontend-ideal/`, and Next.js allows only
one dev server per directory. `npm run test` therefore runs it *before* the app it keeps running, and
skips it (with a message) when a dev server for the app is already running — use `npm run test:stop`
first if you want it included in that situation. If the verification ever finds the dev server dead
(for example a stale dev build left by another server), `npm run test` clears the dev build, restarts
the app and verifies once more automatically, then reports the error if it still fails.

## The core workflow

```
Graph  →  Crowd  →  Disruption  →  Prediction  →  Optimization
                                                       ↓
                                                   Simulation
                                                       ↓
                                                  Optimization
                                                       ↓
                                      Operator approval → Live state
```

Each stage has exactly one owner and one job:

| Stage | Question it answers |
| --- | --- |
| **Graph** | What exists, where, and what is its configured capacity? |
| **Crowd** | Where are people now, and what are the current crowd metrics? |
| **Disruption** | What operational condition changed, and what does it affect? |
| **Prediction** | What is likely to happen next? |
| **Optimization** | What could we change, and what would happen if we changed it? |
| **Simulation** | What actually happens if we execute this scenario? |
| **Operator** | Do we apply this change to the live environment? |

A feedback loop from Simulation back into Optimization is intentional: candidate strategies are evaluated in the sandbox, and Optimization ranks them using the measured outcomes.

---

## Repository layout

```
docs/                      Product documentation (start here)
  01-product-overview.md   …through… 10-project-and-submission-brief.md
  reference/               Engineering contracts and historical records
engine/src/                Deterministic crowd/graph simulation engine
integration/               Weather + public signals, engine → API transport, engine runner
strategy/src/              Decision intelligence (AI layer, policy, strategy catalog, workflow)
backend/app/               FastAPI API, persistence, workflow and adapters
src/                       Vite/React command center dashboard (weather digital twin)
frontend-ideal/            Next.js EventFlow operator console
scripts/                   Development, env-sync, engine harness and P3 push scripts
tests/                     Root Vitest suites (engine, weather, integration, dashboard)
team.docs                  Document tracker for the full EV-001 … EV-045 set (historical)
README.md                  This file
```

## Documentation

The documentation is product-oriented: read it in order and you will understand EventFlow without
reading the source. Start at [`docs/README.md`](docs/README.md).

| Document | Answers |
| --- | --- |
| [`01-product-overview.md`](docs/01-product-overview.md) | What EventFlow is and why anyone should care |
| [`02-problem-and-use-cases.md`](docs/02-problem-and-use-cases.md) | The operational problem, who has it, and what it costs |
| [`03-product-capabilities.md`](docs/03-product-capabilities.md) | What the product can do today, with inputs and outputs |
| [`04-user-journeys-and-workflows.md`](docs/04-user-journeys-and-workflows.md) | How an operator actually uses it |
| [`05-system-architecture.md`](docs/05-system-architecture.md) | The components and how they cooperate |
| [`06-intelligence-and-decision-engine.md`](docs/06-intelligence-and-decision-engine.md) | How EventFlow decides (deterministic vs AI) |
| [`07-data-metrics-and-outputs.md`](docs/07-data-metrics-and-outputs.md) | What it measures, and what comes out |
| [`08-demo-and-scenario-playbook.md`](docs/08-demo-and-scenario-playbook.md) | How to demonstrate it, step by step |
| [`09-product-requirements-and-roadmap.md`](docs/09-product-requirements-and-roadmap.md) | Implemented / partial / planned |
| [`10-project-and-submission-brief.md`](docs/10-project-and-submission-brief.md) | The executive brief for judges and stakeholders |

[`docs/reference/`](docs/reference/README.md) holds the engineering contracts (behaviour, field
names and units) — read those when you are changing the system, not when you are learning the
product. [`team.docs`](team.docs) is the original planning tracker (EV-001 … EV-045); its status
column is historical, and the current status lives in `docs/09`.

---

## Key concepts

A few terms that mean something specific in this project:

| Term | Meaning |
| --- | --- |
| **Node capacity** | How many people a location can hold. Unit: **people**. |
| **Node `throughput_capacity`** | How fast a location can serve people. Unit: **people/minute**. |
| **Edge capacity** | How much flow a connection can carry. Unit: **people/minute**. |
| **Initial Graph** | The locked pre-event baseline. Never modified. |
| **Current Graph** | The latest *authorized* operational configuration. |
| **Disruption severity** | How serious a disruption is. Never converted into a crowd metric, capacity, probability or score. |
| **Strategy** | A bounded, proposed set of parameter changes. It is not applied until an operator approves it. |

---

## Current status

- The deterministic engine (digital twin, capacity metrics, simulation with queues, disruption
  handling, scenario sandbox, optimization and ranking) is implemented and tested.
- The FastAPI backend (contracts, persistence, roles, the strategy lifecycle and read models) is
  implemented and tested; it needs a reachable PostgreSQL database configured in `backend/.env`.
- The Next.js operator console and the root Vite/React command center dashboard both run; the
  console's AI strategy, live-route and delivery flows need the orchestrator service to be
  configured, and say so when it is not.
- The live weather digital twin runs on live data with labelled fallbacks.
- The traveler application and a trained forecasting model are not implemented; see
  [`docs/09-product-requirements-and-roadmap.md`](docs/09-product-requirements-and-roadmap.md) for
  the full implemented / partial / planned breakdown.
