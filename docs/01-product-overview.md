# 01 — Product Overview

**EventFlow — crowd-flow decision support for large events.**

> EventFlow models a venue as a digital twin, simulates how crowds move through it, detects and
> forecasts congestion, generates candidate mitigation strategies, tests each one in a sandbox, and
> hands the ranked results to a human operator for approval. Nothing changes in the live event
> without an operator approving it.

| | |
| --- | --- |
| **Category** | Operational decision support / digital twin for events |
| **Primary users** | Event operations coordinators and organizers |
| **Core promise** | Know where the crowd will break before it breaks — and know which intervention helps |
| **Decision rule** | The system recommends; the operator decides. Every action requires recorded approval |
| **Today** | Working end-to-end: digital twin, deterministic simulation, capacity and congestion analysis, strategy sandbox, ranking, alerts, live weather-driven what-if, operator console and API |

---

## Executive summary

Large events fail in predictable ways: a gate gets closed, a train is cancelled, rain compresses
everybody into the same corridor, and a queue that looked fine twenty minutes ago becomes a safety
incident. Operators react using fragmented information — radio reports, camera feeds, experience —
and they usually have one shot at a decision.

EventFlow gives the operator a simulated copy of the venue and a way to ask "what if" *before*
committing. It:

1. **Models** the venue and its surroundings as a graph of nodes and edges with real capacities.
2. **Simulates** crowd movement through that graph in fixed, deterministic timesteps.
3. **Measures** occupancy, utilization, queues, flow and congestion at every entity, every step.
4. **Injects disruption** — a closed gate, a blocked corridor, reduced capacity, bad weather.
5. **Compares** the baseline and the disrupted world using the same engine, so the difference is
   measured rather than asserted.
6. **Generates and ranks** bounded mitigation strategies by simulating the outcome of each.
7. **Explains** the result in operator language and raises alerts.
8. **Hands control back** to a human who approves, rejects or ignores the recommendation.

Everything the operator sees is either measured by the engine, stored from a validated input, or
explicitly labelled as missing. EventFlow does not fabricate numbers.

---

## The problem it solves

Crowd incidents at large events are rarely caused by a single unknown event. They are caused by
**accumulation**: people arrive faster than a gate serves them, a corridor's flow capacity is
breached, a queue grows behind a bottleneck that nobody can see, and congestion in one place pushes
people into a worse place.

The operator's real question is never "how many people are there". It is:

> *"If I reduce arrivals at the north gate and open the east corridor, will the transit hub clear —
> and can I prove it before I do it?"*

Answering that today requires guesswork, spreadsheets, and a decision that cannot be undone. See
[02 — Problem & Use Cases](02-problem-and-use-cases.md).

---

## Who it is for

| User | What they need | What EventFlow gives them |
| --- | --- | --- |
| **Operations coordinator** (approving authority) | Confidence before acting on a live event | Simulated outcomes per candidate strategy, ranked, with the constraints each one respects |
| **Event organizer** | A single picture of the event's pressure points | Live map, capacity/occupancy per entity, alerts, and an audit trail of what was decided |
| **Venue / crowd safety staff** | Early warning of where crowding will build | Congestion, queue and bottleneck indicators per node and edge, plus a forecast horizon |
| **Transport and provider partners** | Clear, role-specific instructions after a decision | Approved-response directives addressed to transportation, hospitality/providers and travelers |
| **Evaluator / stakeholder** | Evidence that the system is real, not a mock-up | A deterministic engine, published contracts, runnable test suites and live data with honest labelling |

---

## Product vision

**One live model of the event, one honest simulation, one human decision at a time.**

EventFlow is deliberately not an autonomous control system. Crowd safety decisions carry legal and
human consequences, so the product is built around three convictions:

1. **Determinism beats plausibility.** If the same inputs cannot produce the same output twice, the
   result cannot be defended after an incident.
2. **A recommendation without an explanation is unusable.** Every alert and strategy carries the
   numbers, thresholds and reasoning behind it.
3. **Honest gaps are safer than invented values.** When data is missing or a service is down, the
   product says so — with the real state visible — instead of showing a confident-looking number.

---

## Core value proposition

| Instead of… | EventFlow gives you… |
| --- | --- |
| Reacting to crowding once it appears on cameras | A measured congestion picture per node and edge, step by step |
| Debating whether an intervention "should" help | The same intervention simulated on a copy of the venue, with deltas |
| A single hand-picked plan | Multiple bounded candidates ranked by measured outcome |
| An unexplained AI answer | Deterministic numbers first, AI narrative second, both labelled |
| Changing the live event and hoping | An approval gate: simulated → approved → executed, recorded |

---

## Key capabilities

All of these are described in detail — with status labels — in
[03 — Product Capabilities](03-product-capabilities.md).

| Capability | One-line description |
| --- | --- |
| **Event & venue modelling** | Build the event's venue as a validated node/edge digital twin |
| **Crowd simulation** | Advance crowd groups through the graph in deterministic timesteps |
| **Capacity & occupancy analysis** | Per-entity holding capacity, service rate, occupancy, utilization, overflow |
| **Queue & congestion analysis** | Detects queues, bottlenecks and density bands, with alerts when they change |
| **Route analysis** | Finds the fastest feasible route, then re-routes around congestion |
| **Disruption simulation** | Applies closures, capacity reductions and travel-time changes to an isolated copy |
| **Scenario sandbox** | Runs any scenario against a copy — live state is never mutated |
| **Strategy generation** | Produces bounded candidate interventions from a defined parameter set |
| **Optimization & ranking** | Simulates each candidate and ranks by a weighted, normalized objective |
| **Alerts** | Threshold crossings, queue growth, density escalation and bottleneck events |
| **AI-assisted decision support** | Explains results and drafts operator-facing recommendations on top of engine numbers |
| **Scenario comparison** | Baseline vs what-if deltas computed from two engine runs |
| **Visualization** | Live map of the venue, node/edge detail, forecasts, execution status |
| **Operational delivery** | Approved strategies become role-specific directives and an audit timeline |
| **Weather digital twin** | Live weather becomes an event scenario and a what-if comparison |

---

## What makes EventFlow different

1. **The simulation is the product, not a demo prop.** One deterministic engine
   (`engine/src`) drives the digital-twin what-if, the strategy sandbox, the backend simulation
   results and the optimization ranking. It uses no wall clock, no random iteration and no
   uncontrolled concurrency, so identical inputs always produce identical outputs.
2. **Isolation is structural, not a promise.** A scenario is applied to a *copy* of the graph.
   Testing a catastrophic intervention cannot damage the live event state, and this is verified by
   tests that assert the inputs are unchanged after a run.
3. **AI is bounded by design.** The AI layer selects from a fixed strategy catalog, explains numbers
   the engine produced, and is explicitly forbidden from inventing measurements or overriding safety
   constraints. When no AI provider is configured, the deterministic path still works.
4. **The approval gate is real.** A strategy moves through simulated → approved → executed states
   with recorded authorship. There is no hidden "execute" path, and approval is restricted to the
   coordinator role.
5. **Honest degradation everywhere.** A missing API key, an unreachable service or absent data
   produces a visible disconnected/empty state, never an invented figure.

---

## High-level workflow

```mermaid
flowchart LR
  A[Event & venue] --> B[Digital twin]
  B --> C[Crowd & conditions]
  C --> D[Baseline simulation]
  D --> E[Risk: congestion, queues, bottlenecks]
  E --> F[Scenario & disruption]
  F --> G[Strategy candidates]
  G --> H[Sandbox simulation per candidate]
  H --> I[Ranked recommendations & alerts]
  I --> J{Human approval}
  J -->|Approved| K[Execution & delivery]
  J -->|Rejected| E
  K --> L[Post-event record]
```

The same loop is described from the operator's seat in
[04 — User Journeys & Workflows](04-user-journeys-and-workflows.md), and as a
scripted presentation in [08 — Demo & Scenario Playbook](08-demo-and-scenario-playbook.md).

---

## Expected outcomes

| Outcome | How it shows up |
| --- | --- |
| Earlier warning | Congestion, queue and bottleneck alerts fire while there is still time to intervene |
| Fewer blind decisions | Each option comes with a simulated outcome and the constraints it respects |
| Defensible decisions | Deterministic, reproducible runs and a recorded approval trail |
| Better use of existing capacity | Interventions are ranked by measured effect, not by intuition |
| Shared understanding | Transport, providers and travelers receive the same approved decision, scoped to them |

---

## Current status at a glance

Verified against the repository on the date of this documentation pass:

| Area | Status |
| --- | --- |
| Deterministic simulation engine | **IMPLEMENTED** — graph, routing, capacity metrics, queueing, disruption and scenario isolation |
| Strategy sandbox and candidate ranking | **IMPLEMENTED** (deterministic bounded candidate set; no native OR-Tools solver — see [09](09-product-requirements-and-roadmap.md)) |
| Backend API, persistence, auth, workflow | **IMPLEMENTED** — FastAPI + PostgreSQL, role-scoped approvals, internal ingestion endpoints |
| Operator console (Live Map → AI Sandbox → Updates → Reports → Administrator) | **IMPLEMENTED**; strategy generation and dispatch require the external orchestrator service to be configured |
| Command center dashboard + live weather digital twin | **IMPLEMENTED** — live weather and public signals with labelled fallbacks |
| AI decision support | **PARTIAL** — implemented behind an interface with a mock/deterministic fallback; production-quality answers require a configured model provider |
| Forecast/prediction | **PARTIAL** — ingestion, storage and a forecast read-model are implemented; the values are produced by an external producer, and no trained forecasting model ships in this repository |
| Traveler-facing app | **PLANNED** |
