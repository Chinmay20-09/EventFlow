# 09 — Product Requirements & Roadmap

This document separates what is **implemented today** from what is **partial** and what is
**planned**. It is derived from the repository, not from intentions: every IMPLEMENTED claim below
corresponds to code that runs and, in most cases, to a passing test.

## 1. Product goals

| # | Goal | Success looks like |
| --- | --- | --- |
| G1 | Make crowding visible before it becomes an incident | Congestion, queue and bottleneck signals per entity, per step, with alerts on escalation |
| G2 | Let an operator test an intervention before applying it | Any scenario runs on an isolated copy and returns a measured outcome |
| G3 | Recommend the best available option, and explain why | Multiple bounded candidates simulated and ranked with explicit rejection reasons |
| G4 | Never let the system act without a human | Approval is role-restricted, recorded, and the only path to execution |
| G5 | Be defensible afterwards | Deterministic runs, stored simulation results separate from live state, auditable timeline |
| G6 | Never invent data | Provenance labels everywhere; missing data and services show their real state |
| G7 | Degrade honestly, keep working | Engine, dashboard and API continue to function when weather, AI or delivery services are unavailable |

## 2. Functional capabilities

### IMPLEMENTED

| Area | Capability |
| --- | --- |
| Digital twin | Validated node/edge graph with physical, operational and throughput capacities; active entries/exits; isolated copies |
| Crowd model | Aggregated crowd groups with location, destination, speed, route and flexibility; five-state lifecycle |
| Simulation | Fixed-timestep propagation, admission limits, service budgets with priority and queue order, load-based slowdown, deterministic re-routing, explicit stopping |
| Metrics | Occupancy, inflow/outflow, holding/service/flow utilization, queue, overflow, bottleneck flag, load band, per entity per step |
| Routing | Congestion-aware lowest-travel-time path search with deterministic tie-breaks and no-route results |
| Disruptions | Canonical closure/capacity/restriction/travel-time types plus weather, lifecycle status, declared operational effects, restrictive deterministic reconciliation, explicit validation |
| Scenarios | Scenario schema with graph/crowd/disruption/timing overrides, captured-state baselines, isolation, and multi-scenario comparison with deltas |
| Optimization | Bounded candidate changes, feasibility checks (locks, budget, bounds, connectivity), per-candidate simulation, weighted normalized objective, deterministic ranking, `NO_FEASIBLE_CANDIDATES` status |
| Optimization levers evaluated | Node capacity, edge capacity, node service rate, gate status (with a change budget) |
| Alerts & events | Threshold crossings, overload, high density, queue growth, stalled queues, arrivals/releases, disruption activation/resolution; machine-readable warnings |
| Weather | Live weather with labelled fallback; severity bands mapped to disruption + travel-time/capacity overrides; baseline vs what-if comparison; map overlay data |
| Public signals | Collection, classification and relevance scoring with source and live/demo badges; context only |
| AI layer | Intent, entity extraction, context building, catalog-based strategy selection, model-backed and mock providers, guardrails, structured output requiring deterministic validation, weather-impact narrative with labelled confidence |
| Priority policy | Safety-first hierarchy, hard constraints vs soft objectives, configurable weights |
| Decision workflow | Reasoning-stage state machine and a persisted strategy lifecycle with allowed transitions |
| Backend API | Health, auth (register/login/me), events, nodes, edges, crowd, disruptions, predictions, strategy sets and strategies, simulation, approval, rejection, execution, settings, dashboard/zones/alerts/timeline read models, recommendation, forecast, current state, live updates, internal ingestion endpoints |
| Auth & roles | Token auth, role always re-resolved from storage, coordinator-only approval, organizers for authoring, visitors read-only |
| Persistence | Relational store for events, twin, crowd state, disruptions, predictions, strategy sets/strategies, simulation results, approvals, executions, users, settings; startup schema creation and migrations; idempotent development seed |
| Engine integration | Backend executes the real engine through a Node runner (JSON over stdio) with a documented mock fallback; results stored separately from live state |
| Operational delivery | Approved responses become per-group directives with delivery status |
| Operator console | Sign-in/owner approval, event settings and geography, locked framing, nodes/routes, live map, incident capture, AI strategies, simulation, approval, delivery, reports with export, administration |
| Command center dashboard | Overview, live crowd map, alerts, execution status, activity log, crowd monitor, predictions, strategies, capacity settings, sandbox and review modals, weather digital twin |
| Honest degradation | Live/demo/what-if/mock/unavailable labels on every data surface |
| Test suites | Engine (26), full root suite (109 tests / 9 files), backend (172), console unit (5) and a contract-level API suite |

### PARTIAL

| Capability | What exists | What is missing |
| --- | --- | --- |
| Forecasting / prediction | Ingestion endpoint, storage of the latest prediction per node, forecast read-model and forecast UI | The values are produced outside the engine; no trained or in-repo forecasting model. A deterministic fallback contract is specified in the reference set but is not the shipping implementation |
| AI decision support | Full layer with guardrails and a deterministic/mock provider | Live-model usefulness depends on a provider being configured; conversational depth is limited by design |
| Optimization solver | Deterministic bounded candidate generation + simulation-based evaluation and ranking; solver interface in place | Native constraint solver (for example CP-SAT) and the wider lever set it would unlock |
| Multi-entry demand rebalancing | The demand-share parameter exists in the model; the sandbox refuses interventions that require entrance-generated demand | Entrance-generated demand and multi-entry allocation |
| Disruption lifecycle provenance | Lifecycle status, timing and applied effects | Full provenance history of every effect transition (documented as remaining work in the reference status) |
| Weather/transport ingestion | Weather is live and mapped; transport-driven disruptions can be modelled | Automatic ingestion of an external transport operator feed |
| Identity | Console owner/administrator accounts; backend coordinator/organizer/visitor roles | A single shared identity across both surfaces |

### PLANNED

| Item | Why it is not done yet |
| --- | --- |
| Native optimization solver | Deliberately deferred behind the existing solver boundary; the ranking pipeline already works without it |
| Trained forecasting models | Explicitly deferred; requires historical event data and an evaluation harness |
| Traveler-facing application | Specified only; the approved-response model already carries traveler directives |
| Multi-event / historical comparison | Requires historical storage and a comparison view |
| Transport and provider data feeds | Requires partner integration agreements |
| Production deployment, shared storage and a real authentication policy | Out of hackathon scope; the console store is explicitly single-machine |
| Automated response execution | Deliberately out of scope: a human must approve |

## 3. Non-functional requirements

| # | Requirement | How the product meets it |
| --- | --- | --- |
| N1 | **Determinism** | No wall clock, no randomness, no unordered iteration in the engine; stable tie-breaks in routing and ranking; identical inputs produce identical outputs |
| N2 | **Isolation** | Scenarios run on copies; tests assert inputs are unchanged after a run; simulated results are stored apart from live state |
| N3 | **Honesty** | Every data surface carries a provenance label; unavailable data is shown as unavailable; mock adapters identify themselves |
| N4 | **Validation** | Graphs, disruptions, effects, overrides, candidates, settings and role permissions are validated up front with named errors |
| N5 | **Auditability** | Approval authorship and timing recorded; workflow state written in one place; records never hard-deleted; exportable timeline |
| N6 | **Safety** | Safety-first priority order; coordinator-only approvals; approval triggers execution; no automatic retry; no duplicate execution |
| N7 | **Failure isolation** | A backend outage cannot stop the engine; a language-model failure falls back to deterministic copy and never blocks recording; weather failure shows a labelled fallback |
| N8 | **Cross-platform operation** | Node- and Python-based commands that work on Windows, macOS and Linux; the backend runner resolves the interpreter per platform |
| N9 | **No committed secrets** | Environment files are git-ignored; keys are documented as placeholders; development defaults are refused in non-development environments |
| N10 | **Reproducible setup** | A single root test command launches, seeds, verifies and tests the console; lockfiles present for both applications |

## 4. Current implemented scope, by surface

| Surface | Scope today |
| --- | --- |
| Deterministic engine | Complete for the documented contracts, with the partial items in §2 |
| Weather digital twin | Complete: live weather, severity mapping, two isolated runs, comparison, map overlay, narrative |
| Backend API | Complete for the documented endpoints and roles; prediction values are ingested |
| Operator console | Complete for its own local workflow; AI strategies, live routes and delivery require the orchestrator service |
| Command center dashboard | Complete as a watch-and-rehearse surface, including the engine-backed digital twin |
| Reports & audit | Complete: incidents, strategies, simulations, approvals and delivery in one timeline |

## 5. Hackathon scope (what the submission stands on)

1. **A deterministic crowd engine** with validated contracts, queues, capacity semantics, routing and
   disruption handling — the hard, defensible part.
2. **Structural scenario isolation**, which makes rehearsing a disaster safe.
3. **Simulation-based optimization and ranking**, with rejection reasons rather than silent drops.
4. **A real approval boundary**, enforced by role and recorded.
5. **A live weather-driven what-if** that demonstrates the whole loop with live external data.
6. **Honest degradation**, which is unusual in hackathon prototypes and immediately visible to an
   evaluator.

## 6. Known limitations (stated plainly)

| Limitation | Consequence | Where it is visible |
| --- | --- | --- |
| No native constraint solver | The candidate space is bounded and deterministic; not an exhaustive optimum | Optimization results identify the solver used |
| No trained forecasting model | Forecast values depend on an external producer | Forecast views are empty rather than fabricated when nothing is ingested |
| AI depends on a configured provider | Without a key, explanations fall back to deterministic behaviour | Frontend surfaces show the deterministic path |
| Two identity systems | No single sign-on between console and API | Documented in [05](05-system-architecture.md) |
| Console store is single-machine | Not a production multi-process datastore | Documented in the console README and here |
| External orchestrator required for AI strategies, live routes and delivery | Those console flows are inactive until configured | Disconnected states are shown honestly |
| Disruption provenance and full adjustment ledgers | Some lifecycle history is not yet recorded | Reference status documents |
| Transport feed ingestion | Transport disruptions are modelled manually | This document |

## 7. Roadmap

```mermaid
flowchart LR
  A[Now: deterministic core,<br/>sandbox, ranking,<br/>approval, weather twin] --> B[Near: native solver<br/>+ lever set]
  B --> C[Near: shared identity<br/>+ shared storage]
  C --> D[Mid: trained forecasting<br/>with evaluation harness]
  D --> E[Mid: traveler app<br/>+ transport feeds]
  E --> F[Later: historical<br/>event learning]
```

| Horizon | Item | Unlocks |
| --- | --- | --- |
| **Now** | Deterministic core, scenario sandbox, ranking, approval boundary, weather twin, operator console, API | The complete decision loop |
| **Near** | Native optimization solver behind the existing interface | Larger, better-optimised candidate sets (for example coordinated multi-gate changes) |
| **Near** | Shared identity and shared storage | One deployment, one account model, multi-user operations |
| **Mid** | Forecasting models with a baseline requirement and an evaluation harness | Earlier warnings with measurable accuracy claims |
| **Mid** | Traveler application and transport/provider feeds | End-to-end communication with the people on the ground |
| **Later** | Historical event learning | Venue-specific calibration from previous events |

Roadmap items are ordered by dependency, not by date. Each one is deliberately behind an existing
boundary (solver interface, prediction ingestion, directive model), so adopting it does not require
re-architecting the product.

## 8. How to verify the claims in this document

| Claim type | Verify by |
| --- | --- |
| Engine behaviour and isolation | `npm run test:unit` (109 tests) and `npm run test:crowd` (deterministic harness) |
| Backend contracts, roles and workflow | `cd backend && ./.venv/Scripts/python.exe -m pytest -q` (172 tests) |
| Console behaviour and auth | `npm run test` (launches, seeds, verifies and tests the console) |
| Engine ↔ backend integration | `npm run push:p3` and the backend's P1 ingestion tests |
| Live weather mapping | The dashboard's digital-twin panel, with its provenance badges |
