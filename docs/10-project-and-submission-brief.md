# 10 — Project & Submission Brief

*Executive-level summary of EventFlow: what it is, why it exists, what it does today, and where it
goes next. Written for judges, mentors, evaluators and stakeholders.*

---

## EventFlow in one paragraph

EventFlow is a crowd-flow decision-support system for large events. It turns a venue into a
simulatable **digital twin**, simulates how crowds move through it, measures where capacity is being
breached, tests mitigation strategies in an isolated **sandbox** before anything changes, ranks the
options by measured outcome, and hands the result to a human operator to approve. Nothing changes in
the live event without an operator approving it.

**Category:** operational decision support / digital twin for event crowd safety.
**Status:** working end-to-end in this repository; deterministic engine, backend, operator console,
dashboard and live weather-driven what-if all run today.

---

## The problem

Events concentrate thousands of people into a small number of gates, corridors and transit links,
each with a hard limit expressed in **people per minute**. Crowd safety incidents are rarely caused by
a single surprise: they are caused by **accumulation at a bottleneck while attention is elsewhere**.
By the time crowding is visible, the operator has minutes and almost no reversible options.

Operators today work from static plans, headcounts, camera feeds and experience. They cannot test a
decision before making it, they cannot compare two plausible options with evidence, and after the
event they cannot show what was predicted, decided and executed.

---

## The solution

| Operational need | EventFlow's answer |
| --- | --- |
| See crowding before it happens | Per-entity occupancy, utilization, queues, flow and congestion, measured at every step, with escalation alerts |
| Test a decision first | Any scenario — closures, reduced capacity, blocked corridors, weather — is applied to a **copy** of the twin and simulated |
| Choose between options | Bounded candidate strategies are simulated and ranked by a weighted objective, with named rejection reasons for the losers |
| Act with a defensible process | A coordinator approves; approval is recorded, triggers execution, and cannot be bypassed |
| Tell everyone what to do | The approved response becomes role-specific directives for transportation, providers and travelers, with delivery status |
| Explain it afterwards | One audit timeline of incidents, simulations, approvals and delivery, exportable |

---

## Target users

| User | Their need |
| --- | --- |
| **Operations coordinator** | Confidence before acting; authority that is clear and recorded |
| **Event organizer** | A single picture of pressure points and a defensible decision trail |
| **Crowd safety staff** | Early warning of where accumulation will occur, and how much time is left |
| **Transport & service providers** | Clear, scoped instructions from one approved decision |
| **Travelers** | Where not to go, and how to leave (traveler application **planned**) |
| **Regulators / evaluators** | Reproducible results, explicit contracts, and a recorded decision process |

---

## Key innovation

**The simulation is the product, not a demo prop — and the AI is not allowed to touch the numbers.**

1. **One engine owns every figure.** The dashboard's what-if, the strategy sandbox, the backend's
   simulation results and the optimization ranking all read the same deterministic calculation.
   No screen can disagree with another about the same quantity.
2. **Isolation is structural.** Scenarios run on copies of the twin. Rehearsing a catastrophic
   intervention cannot damage the live event, and tests assert that inputs are unchanged after a run.
3. **Determinism as a safety property.** No wall clock, no randomness, no unordered iteration, stable
   tie-breaks everywhere. The same inputs produce the same output, so a decision can be reconstructed
   and defended after an incident.
4. **AI bounded by construction.** The AI selects from a fixed strategy catalog and explains numbers
   the engine produced. It may not compute, override, execute or invent — and when no model provider
   is configured, the product still works and labels the deterministic path.
5. **Honest degradation.** Missing keys, unreachable services and absent data produce labelled
   fallback, disconnected or unavailable states. Never an invented number.

---

## Product workflow

```mermaid
flowchart LR
  A[Event &<br/>venue] --> B[Digital<br/>twin]
  B --> C[Crowd &<br/>conditions]
  C --> D[Baseline<br/>simulation]
  D --> E[Congestion, queues,<br/>bottlenecks, alerts]
  E --> F[Disruption /<br/>scenario]
  F --> G[Strategy<br/>candidates]
  G --> H[Sandbox run<br/>per candidate]
  H --> I[Ranked options<br/>+ explanations]
  I --> J{Human<br/>approval}
  J -->|Approved| K[Execution &<br/>stakeholder delivery]
  J -->|Rejected| E
  K --> L[Audit &<br/>reports]
```

Two surfaces serve this loop:

- **Operator console** — sign-in and account approval, event and geography setup, live map with
  nodes/routes, incident capture, AI strategies, simulation, approval, stakeholder delivery, reports.
- **Command center dashboard** — headline state, live crowd map, alerts, crowd monitor, predictions,
  strategies, capacity settings, strategy sandbox and review, and the live weather digital twin.

---

## Core technology

| Component | What it is |
| --- | --- |
| **Deterministic engine** | TypeScript core: validated digital twin, congestion-aware routing, capacity metrics, fixed-timestep crowd propagation with queues and service budgets, disruption handling, scenario sandbox, optimization and ranking |
| **Decision intelligence** | Explainable AI layer: intent, context, catalog-based strategy selection, guardrails, priority policy, decision workflow |
| **Platform / API** | FastAPI backend: contracts and validation, relational persistence, role-based auth, the strategy lifecycle state machine, read models, live updates, internal ingestion endpoints |
| **Interface** | A Next.js operator console and a React command-center dashboard |
| **Integrations** | Live weather and public signals, an engine-to-API transport with retry and queueing, and a Node runner that lets the backend execute the real engine |
| **Data** | Relational store for the event, twin, crowd state, disruptions, predictions, strategy sets, simulation results, approvals and executions — with simulation results deliberately stored apart from live state |

---

## Intelligence approach

```mermaid
flowchart LR
  Q[Question / condition] --> C[Deterministic computation]
  Q --> AI[Bounded AI reasoning]
  AI -->|proposal from a fixed catalog| C
  C -->|measured results| AI
  C --> R[Ranked, measured options]
  AI --> X[Explanation & wording]
  R --> H{Human decision}
  X --> H
```

**Deterministic computation answers "what happens".** Crowd propagation, capacity and utilization,
queues, routing, disruption effects, scenario comparison, candidate evaluation and ranking.

**AI answers "what should we consider, and what does it mean".** Understanding the request, choosing
from the approved strategy catalog, proposing bounded parameters, explaining bottlenecks, and
drafting the operator-facing explanation.

**Why both:** numbers must be reproducible and defensible; explanations must be usable under time
pressure. Neither layer can do the other's job, and the boundary is enforced by validation rather
than convention. The priority order when objectives conflict is fixed and stated: **safety, then
crowd reduction, then cost, then visitor experience.**

---

## Demo story

*North gate failing at a festival during heavy rain.*

1. **Before** — the venue as a graph with real capacities; a baseline run shows the normal state.
2. **Disruption** — rainfall is turned up; the same engine re-runs with weather-derived overrides.
3. **Impact** — measured deltas: congestion, queue, arrivals, capacity violations.
4. **Analysis** — the affected links and congested nodes are named, and the explanation quotes the
   engine.
5. **Optimization** — candidate responses are simulated and ranked by measured outcome.
6. **Response** — a coordinator approves; approval is recorded and becomes role-specific directives.
7. **Improved outcome** — the comparison shows the improvement; the live event was never touched, and
   returning the rainfall to baseline reproduces the original numbers exactly.

The full scripted version, with timings, tracks and failure drills, is
[08 — Demo & Scenario Playbook](08-demo-and-scenario-playbook.md).

---

## Measurable outcomes (verifiable today)

| Claim | Evidence |
| --- | --- |
| The engine, its isolation guarantee and the dashboard behave as documented | **109 tests** in the root suite (including 26 engine tests) |
| Backend contracts, roles, error handling and the workflow state machine hold | **172 tests** pass in the backend suite |
| The operator console launches, authenticates and enforces its guards | The single root test command launches, seeds, verifies and tests it (plus 5 unit tests) |
| Rehearsals cannot mutate live state | Isolation is asserted by tests that check inputs are unchanged after a what-if run |
| The engine works outside its own process | The backend executes the real engine through a Node runner over JSON, exercised by an end-to-end backend test |
| Conclusions are reproducible | Deterministic engine semantics and stable ordering; comparisons state their baseline and refuse incompatible runs |

**Stated honestly:** EventFlow has not been deployed at a real event. The outcomes demonstrated are
*simulated* deltas on a modelled venue, produced by the same engine the product uses — not field
measurements of crowd incidents prevented.

---

## Limitations (disclosed, not hidden)

| Limitation | Impact |
| --- | --- |
| No native constraint solver yet — candidate generation is bounded and deterministic | Ranking is over a bounded candidate set, not a proven global optimum |
| Prediction values are ingested, not produced in-repo; no trained forecasting model | Forecasting depends on an external producer; the product never fabricates a forecast |
| AI usefulness depends on a configured model provider | Without one, the deterministic path is used and labelled |
| Console identity (owner/administrator) and API identity (coordinator/organizer/visitor) are separate | No single sign-on today |
| The console's data store is single-machine | Correct for demos and local operation; production needs shared storage and a real auth policy |
| AI strategy generation, live routes and delivery need the external orchestrator service | Those console flows are inactive until it is configured, and say so |
| No traveler application | Traveler directives exist; the app does not |
| Disruption/lifecycle provenance is incomplete in places | Some history is not yet recorded |

---

## Future vision

**Near term.** A native optimization solver behind the existing interface (larger, coordinated
interventions), shared identity and shared storage for multi-user operation.

**Mid term.** Trained forecasting with a required baseline and an evaluation harness, plus a traveler
application and transport/provider data feeds — closing the loop from sensing to action to the people
on the ground.

**Long term.** Historical event learning, so a venue's model calibrates itself from how it actually
behaved, and EventFlow becomes the standard rehearsal tool before any large gathering.

Every roadmap item sits behind a boundary that already exists — the solver interface, the prediction
ingestion path, the directive model — so growth does not require re-architecting.

---

## Where to read more

| Question | Document |
| --- | --- |
| What is EventFlow? | [01 — Product Overview](01-product-overview.md) |
| Why does it exist? Who has the problem? | [02 — Problem & Use Cases](02-problem-and-use-cases.md) |
| What can it do today? | [03 — Product Capabilities](03-product-capabilities.md) |
| How is it used? | [04 — User Journeys & Workflows](04-user-journeys-and-workflows.md) |
| How do the parts fit together? | [05 — System Architecture](05-system-architecture.md) |
| How does it decide? | [06 — Intelligence & Decision Engine](06-intelligence-and-decision-engine.md) |
| What does it measure and produce? | [07 — Data, Metrics & Outputs](07-data-metrics-and-outputs.md) |
| How do we demonstrate it? | [08 — Demo & Scenario Playbook](08-demo-and-scenario-playbook.md) |
| What is implemented, partial and planned? | [09 — Product Requirements & Roadmap](09-product-requirements-and-roadmap.md) |
| Exact contracts and units | [docs/reference/](reference/README.md) |
| How to run it | [README.md](../README.md) at the repository root |
