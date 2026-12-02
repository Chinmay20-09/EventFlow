# 05 — System & Product Architecture

This is the one document where the system's technical structure is explained. It stays at the level
needed to trust and operate the product; exact contracts live in `docs/reference/`.

## The product pipeline

Everything in EventFlow exists to serve one pipeline:

```mermaid
flowchart TB
  U[Operator] --> UI[EventFlow interface]
  UI --> DI[Decision intelligence]
  DI --> SIM[Deterministic simulation]
  SIM --> OPT[Optimization & ranking]
  OPT --> STR[Strategy & recommendation]
  STR --> AL[Alerts & approvals]
  AL --> EX[Execution & delivery]
  EX --> U
```

| Layer | Question it answers | Owns |
| --- | --- | --- |
| **Interface** | What is happening, and what can I do? | Presentation, operator input, live state display |
| **Decision intelligence** | What does the operator mean, and what should they consider? | Intent, candidate selection, explanation, recommendation copy |
| **Simulation** | What actually happens if the world looks like this? | All crowd and capacity mathematics |
| **Optimization** | Which of these options is best, and why is it best? | Candidate evaluation, weighted objective, deterministic ranking |
| **Strategy & recommendation** | What exactly do we propose changing? | Bounded parameter changes with expected effects |
| **Alerts & approval** | Does this need attention, and who is allowed to act? | Threshold events, role-restricted approval, recorded decisions |
| **Execution & delivery** | What was done, and who was told? | Execution records, role-scoped directives, audit history |

## Component map

```mermaid
flowchart TB
  subgraph Experience["Experience layer"]
    CONSOLE["Operator console (Next.js)<br/>Live Map · AI Sandbox · Updates · Reports · Administrator"]
    DASH["Command center dashboard (React SPA)<br/>Overview · Crowd Monitor · Predictions · Strategies · Settings"]
  end

  subgraph Intelligence["Decision intelligence (P2)"]
    AI["AI layer<br/>intent · context · strategy selection · explanation"]
    POLICY["Priority policy · strategy catalog · guardrails"]
    WF["Decision workflow"]
  end

  subgraph Core["Deterministic core (P1)"]
    GRAPH["Digital twin (validated graph)"]
    RT["Routing"]
    CAP["Capacity & congestion metrics"]
    SIMENG["Simulation"]
    SBX["Scenario sandbox + comparison"]
    OPTIM["Optimization & ranking"]
  end

  subgraph Integration["Integration"]
    WX["Weather + public signals"]
    TRANS["Engine → API transport"]
    RUNNER["Engine runner"]
  end

  subgraph Platform["Platform (P3)"]
    API["Backend API<br/>validation · contracts · errors"]
    AUTH["Authentication & roles"]
    STORE["Operational store<br/>events, twin, crowd, disruptions, predictions,<br/>strategy sets, simulations, approvals, executions"]
    RM["Read models<br/>dashboard · zones · alerts · timeline · forecast"]
    LIVE["Live update broadcast"]
  end

  CONSOLE -->|orchestrator / server API| API
  DASH -->|HTTP API| API
  CONSOLE -->|websocket| LIVE
  API --> AUTH
  API --> RM
  API --> STORE
  API --> RUNNER
  RUNNER --> SIMENG
  WX --> CONSOLE
  WX --> SIMENG
  AI --> POLICY
  AI --> WF
  AI --> RUNNER
  TRANS --> API
  GRAPH --> RT
  GRAPH --> CAP
  RT --> SIMENG
  CAP --> SIMENG
  SIMENG --> SBX
  SBX --> OPTIM
  WX --> SIMENG
```

## The components

### 1. Operator console — `frontend-ideal/`
The event-time application: sign-in and account approval, event settings and geography, the live map
with nodes and routes, incident capture, AI response strategies, strategy simulation, approval,
stakeholder delivery, reports, and administration.

- Runs as a Next.js application on a local Node server.
- Persists accounts, sessions, event framing, nodes, incidents and workflow records in a local
  server-side store; accounts use salted password hashing and an httpOnly session cookie.
- Keeps all route calculation and congestion decisions on the server side of its integration
  boundary — the interface renders what it is given and never invents a route.
- Distinguishes "connected", "empty" and "unavailable" states and shows them as they are.

### 2. Command center dashboard — repository root (`src/`)
The watch-and-rehearse surface: headline state, live crowd map, predictive alerts, execution status,
activity log, crowd monitor, predictions, strategies, capacity settings, the strategy sandbox and
review modals, and the weather digital-twin panel.

- Runs as a Vite/React single-page application; its API calls are proxied to the backend.
- Talks to the backend for health, authentication and stored events.
- Hosts the weather digital-twin panel, which invokes the real engine for both the baseline and the
  what-if runs.

### 3. Decision intelligence — `strategy/src/`
The layer between "what the operator said" and "what the engine must calculate".

- Understands the request (intent, entities, context, clarification).
- Selects candidate strategies from a **fixed catalog** and proposes bounded parameters.
- Applies a priority policy for competing objectives (safety first, then crowd reduction, cost and
  visitor experience).
- Explains simulation results in operator language.
- Enforces guardrails: no invented numbers, no authoritative capacity calculations, no override of
  the deterministic engine's result, no claim that something was executed.
- Has a model-backed provider and a deterministic/mock provider behind one interface, so the product
  still functions — honestly labelled — when no model provider is configured.

### 4. Deterministic core — `engine/src/`
The single source of truth for every crowd, capacity, routing and outcome number in the product.

| Module | Responsibility |
| --- | --- |
| Digital twin | Validates and owns the serializable graph; produces isolated copies for scenarios |
| Routing | Deterministic lowest-cost path search with congestion-aware cost and stable tie-breaks |
| Capacity metrics | Physical vs operational capacity, occupancy, inflow/outflow, utilization, queue, overflow, bottleneck, load band |
| Simulation | Fixed-timestep crowd propagation, queueing and service budgets, admission limits, slowdown, routing and stopping |
| Scenario sandbox | Applies overrides and disruptions to a copy, runs it, and produces a full result |
| Optimization | Bounded candidate generation, per-candidate simulation, weighted normalized objective, deterministic ranking |
| Serialization | One wire format for everything crossing a system boundary |

**Properties that the product depends on:** no wall clock, no random iteration, no uncontrolled
concurrency, explicit ordering everywhere, and plain serializable inputs/outputs.

### 5. Integration — `integration/`
- **Weather and public signals:** turns a live weather reading into validated scenario inputs
  (disruption + overrides) and runs the baseline-vs-what-if comparison; collects public signals as
  context.
- **Engine → API transport:** sends crowd snapshots and completed simulation results to the backend
  with authentication, throttling, retries, backoff and a local queue for undeliverable payloads. It
  never throws: a backend outage cannot stop the engine.
- **Runner and tools:** the Node-side runner that the backend spawns to execute the engine, plus the
  tool registry the intelligence layer uses to request simulations.

### 6. Platform — `backend/`
The API, persistence, validation and state layer.

| Area | Responsibility |
| --- | --- |
| API & contracts | Event, node, edge, crowd, disruption, prediction, strategy-set, simulation, approval, execution, settings, live and internal endpoints with one consistent success/error envelope |
| Authentication & roles | Token-based auth with the role always re-resolved from stored records; coordinator-only approval |
| Operational store | Events, the twin, crowd state, disruptions, predictions, strategy sets and strategies, simulation results, approvals, executions, settings |
| Workflow | The single write path for strategy state transitions; approval triggers execution; duplicate execution blocked |
| Read models | Composed, ready-to-render dashboard, zones, alerts, timeline, recommendation and forecast views |
| Live updates | Broadcasts live node/route/alert changes to subscribed clients |
| Adapters | Explicit seams to the engine, the intelligence layer, and operational delivery — each marked real or mock, with graceful, visible degradation |

## How a request flows

```mermaid
sequenceDiagram
  participant Op as Operator
  participant UI as Interface
  participant AI as Decision intelligence
  participant API as Backend API
  participant Eng as Deterministic engine
  participant DB as Operational store

  Op->>UI: "North gate is failing — what can we do?"
  UI->>AI: situation + request
  AI->>AI: intent, context, strategy candidates from catalog
  AI->>Eng: simulate candidate 1 (isolated scenario)
  Eng-->>AI: measured outcome
  AI->>Eng: simulate candidate 2 (isolated scenario)
  Eng-->>AI: measured outcome
  AI->>API: strategy set + simulation results (validated payloads)
  API->>DB: store strategy set, simulations, workflow state
  API-->>UI: ranked candidates + constraints + reasons
  UI-->>Op: recommendation with explanation
  Op->>API: approve (coordinator role)
  API->>DB: approval + execution record (one transaction)
  API-->>UI: execution status + audit entry
  UI-->>Op: delivery directives per stakeholder group
```

## Architectural principles (and why they are product features)

| Principle | Product consequence |
| --- | --- |
| **One calculation owner** | The engine calculates; the platform validates, stores and serves; interfaces display. Two different screens can never disagree about the same number. |
| **Explicit boundaries** | The engine is network-free; the backend reaches it through a runner and JSON. Each side can be tested and reasoned about alone. |
| **Structural isolation** | Scenarios are copies, so rehearsing a catastrophic intervention cannot damage live state. |
| **Determinism** | The same inputs produce the same result, so a decision can be reproduced and defended afterwards. |
| **Single write paths** | Workflow state changes in exactly one place; graph status has one provenance rule. No route handler or UI can quietly set a state. |
| **Typed, validated inputs** | Invalid graphs, disruptions, effects and scenario overrides are rejected up front with reasons instead of producing plausible nonsense. |
| **Honest degradation** | Missing keys, unreachable services and absent data produce a labelled degraded state, never an invented value. |
| **Failure isolation** | AI, weather and delivery failures cannot stop the deterministic engine or block the event workflow. |

## Data and persistence

| Store | Contents | Notes |
| --- | --- | --- |
| Operational database (backend) | Events, the twin (nodes/edges), crowd state, disruptions, predictions, strategy sets/strategies, simulation results, approvals, executions, users, event settings | Relational, schema created and migrated at startup; simulation results are stored *separately* from live operational state |
| Console local store | Accounts, sessions, approval state, event framing, nodes, incidents and workflow records | Single-machine development store; explicitly not a production multi-process datastore |
| Engine scenario space | In-memory copies of the twin and crowd | Never persisted as live state |

## Runtime requirements

| Component | Requirement |
| --- | --- |
| Operator console | Node 22.13+; a browser map key for map features; an optional orchestrator/websocket service for AI strategies, live routes and delivery |
| Command center dashboard | A Node toolchain for the development server and build; the backend for authentication, health and stored events |
| Backend | Python environment with its declared requirements, and a reachable relational database; optional keys for language-model alert copy and external routing |
| Engine | Runs inside the dashboard at build/runtime and as a local Node process when invoked by the backend; no network, no credentials |

Exact commands and environment variables are in the repository root `README.md`. Exact contracts,
field names and units are in `docs/reference/`.

## Known architectural limitations (stated plainly)

| Limitation | Impact |
| --- | --- |
| Two separate identity systems | The console uses its own local account store with owner approval; the backend API uses token auth with coordinator/organizer/visitor roles. They are not a single sign-on today. |
| External service dependencies | AI strategy generation, live routes, live alerts and stakeholder delivery require the orchestrator/websocket service to be configured. |
| Candidate generation, not a native solver | Optimization uses a deterministic bounded candidate generator and the same engine for evaluation. A native constraint solver is a **PLANNED** upgrade behind the existing solver interface. |
| Prediction values are ingested | The product stores, composes and serves predictions; it does not train or ship a forecasting model. |
| Single-machine console store | Correct for local operation and demos; production requires shared storage and a real authentication policy. |

For the deeper engineering contracts behind each component, see
[docs/reference/](reference/README.md).
