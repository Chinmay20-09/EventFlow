# 04 — User Journeys & Workflows

This document describes EventFlow from the seat of the person using it. It covers the primary
operator journey, the alternate journeys, the decision lifecycle, and the emergency/disruption path.

## The two front doors

EventFlow currently presents two operator-facing surfaces. They use the same engine and the same
product rules, and they are complementary — not alternatives to be kept secret from each other.

| | **Operator console** (`frontend-ideal/`) | **Command center dashboard** (root app, `src/`) |
| --- | --- | --- |
| Format | Next.js application | React SPA |
| Identity | Local account store: first account becomes owner; later accounts need approval | Signs in to the backend API (development default account is documented in the root README) |
| Geography | Real maps, venue framing, nodes and routes | Venue diagram, live crowd map, weather digital twin |
| Purpose | Run the event: model the venue, record incidents, simulate and approve responses, coordinate stakeholders, produce reports | Watch and rehearse: crowd pressure, predictions, strategies, capacity settings, weather what-if |
| Pages | Live Map · AI Sandbox · Updates · Reports · Administrator | Overview · Crowd Monitor · Predictions · Strategies · Settings (plus sandbox and review modals) |

---

## 1. Primary journey — run an event end to end

```mermaid
flowchart LR
  A[Sign in] --> B[Administrator / account approval]
  B --> C[Event settings: name + city]
  C --> D[Frame and lock the event area]
  D --> E[Model nodes and routes]
  E --> F[Watch the live map]
  F --> G[Record an incident]
  G --> H[Generate AI response strategies]
  H --> I[Simulate a strategy]
  I --> J[Review constraints + expected impact]
  J --> K{Approve}
  K -->|Approved| L[Dispatch to stakeholders]
  K -->|Not approved| H
  L --> M[Track delivery status]
  M --> N[Reports: audit timeline]
```

| Step | What the operator does | What EventFlow provides |
| --- | --- | --- |
| 1 | Opens the app while signed out | The sign-in / sign-up screen only — no map, no sidebar, no data |
| 2 | Signs up; the first account becomes the approved owner, later accounts wait for approval | Owner approves or declines pending accounts; approval decisions revoke that account's sessions |
| 3 | Opens **Event settings** and chooses the event name and city | The event's identity and geography, stored server-side |
| 4 | Frames the map and saves the event area | Real bounds, centre and zoom are persisted; the map instance is locked to them |
| 5 | Creates and edits nodes; adds routes between them | Node identity, type, coordinates, capacity and status, persisted with server-generated ids |
| 6 | Watches **Live Map** | The venue with its nodes and routes, plus live information as it arrives |
| 7 | Records an **incident** in AI Sandbox | The incident becomes the situation the intelligence layer reasons about |
| 8 | Requests response strategies | Candidate strategies, each with a description of its benefits and a recommendation marker |
| 9 | Simulates a strategy | A simulated outcome: metrics, predicted crowd reduction, residual risk and the constraints checked |
| 10 | Reviews the result | An explicit approval bar: approval is recorded here, and sending updates is a separate step |
| 11 | Approves | The decision is recorded with its simulated result and its effects |
| 12 | Sends the approved response in **Updates** | Role-specific directives for transportation, hospitality/providers and travelers |
| 13 | Checks delivery status | Per-group status with timestamps, plus the approved response's expected impact |
| 14 | Reviews **Reports** | An audit timeline of incidents, strategies simulated, responses approved and delivery updates, with export |

**Journey rules that are visible to the user**

- Every console page requires an authenticated administrator; the sign-in page contains no product
  data.
- The saved map frame is a *minimum*: the operator can zoom in freely but cannot zoom out past the
  saved level, cannot pan outside the saved bounds, and cannot release the lock without an explicit
  unlock. This keeps everyone looking at the same real area.
- The simulation is never presented as the live event: simulation state is stored and displayed
  separately from live operational state.
- When a required service is not connected, the page says so. No demo numbers are substituted.

---

## 2. Alternate journey — watch and rehearse (command center dashboard)

```mermaid
flowchart TB
  A[Backend connected] --> B[Overview: headline state]
  B --> C[Live crowd map: select a node for detail]
  B --> D[Predictive alerts]
  B --> E[Weather digital twin]
  B --> F[Crowd Monitor]
  B --> G[Predictions]
  B --> H[Strategies]
  B --> I[Settings: event, capacity, alert threshold]
  H --> J[Sandbox: test a strategy]
  J --> K[Review: what changes, what improves]
  K --> L{Approve}
  L --> M[Execution status + activity log]
```

| Step | What the operator does | What EventFlow provides |
| --- | --- | --- |
| 1 | Opens the dashboard | Backend connection status is shown honestly: connected, or the reason it is not |
| 2 | Reads the overview | Event assumptions, live visitor count, capacity and alert threshold, and the current alert set |
| 3 | Inspects the crowd map | The venue diagram with each node's load, plus detail for any selected node |
| 4 | Reads the alerts panel | The alerts that apply to the current situation, and which ones apply to a simulated strategy |
| 5 | Opens **Crowd Monitor** | Per-zone utilization with congestion bands and movement between areas |
| 6 | Opens **Predictions** | Short-horizon forecast cards, the forecast chart, the current recommendation, and a route into the sandbox |
| 7 | Opens **Strategies** | The candidate strategies with their risk levels and expected effect, each testable |
| 8 | Opens **Settings** | The event name, capacity assumptions and alert threshold that the operator controls |
| 9 | Tests a strategy in the sandbox | Redistribution vs additional capacity, side by side, with the effect on each zone |
| 10 | Reviews the strategy | Expected improvements, warnings, and a clear approval decision |
| 11 | Approves | Execution status begins, the activity log records the decision, and a confirmation is shown |

**Why this journey matters:** it is the rehearsal loop. The operator adjusts an assumption, sees the
consequence, and only then decides — without touching the event.

---

## 3. Scenario / what-if journey — weather digital twin

```mermaid
flowchart LR
  A[Live weather at the venue] --> B[Classify rainfall band]
  B --> C[Derive operational effects]
  C --> D[Baseline run: no weather]
  C --> E[What-if run: weather applied]
  D --> F[Compare on the same engine]
  E --> F
  F --> G[Measured deltas]
  G --> H[Map overlay: affected edges, congested nodes]
  G --> I[AI impact analysis with labelled confidence]
  J[Public signals as context] --> I
```

| Step | What the operator does | What EventFlow provides |
| --- | --- | --- |
| 1 | Opens the dashboard's weather panel | Live weather for the venue, badged as live or as a labelled fallback |
| 2 | Reads the venue map | Nodes and connections, with the current state of each |
| 3 | Reads the public signals feed | Recent public observations, badged by source, classified by relevance |
| 4 | Sets a rainfall value to test | A what-if control, explicitly labelled as what-if rather than live |
| 5 | Runs the digital twin | Two isolated engine runs (baseline and weather) and the measured comparison between them |
| 6 | Reads the comparison | Congestion, queue, arrived population and capacity violations, each as baseline vs what-if |
| 7 | Looks back at the map | The affected connections highlighted, and the congested nodes called out |
| 8 | Reads the analysis | An explanation of the delta that quotes the engine's numbers, with confidence labelled as a model estimate with its basis |
| 9 | Returns the rainfall to a low value and re-runs | Values matching the baseline again — proof that the what-if never mutated the live state |

---

## 4. Decision lifecycle — how a decision moves

Two layers of state exist, and both are deliberate.

**A. The persisted strategy lifecycle** (what the backend records and enforces):

```mermaid
stateDiagram-v2
  [*] --> PROPOSED
  PROPOSED --> SIMULATING
  SIMULATING --> SIMULATED
  SIMULATING --> FAILED
  SIMULATED --> SIMULATING : re-simulate
  SIMULATED --> APPROVED
  SIMULATED --> REJECTED
  FAILED --> SIMULATING : retry / revised candidate
  APPROVED --> EXECUTING
  EXECUTING --> COMPLETED
  EXECUTING --> FAILED
  COMPLETED --> [*]
  REJECTED --> [*]
```

Rules the operator experiences: a simulation never auto-approves anything; approval is
coordinator-only; approval triggers execution (there is no separate "execute" button in the API);
duplicate execution is prevented; a failed execution is never retried automatically; approved and
rejected records are permanent.

**B. The intelligence-layer decision workflow** (the reasoning path the AI layer follows):

```
DETECTED → ANALYZING → STRATEGIES_GENERATED → VALIDATING → SIMULATING
        → INTERPRETING → AWAITING_APPROVAL → APPROVED / REJECTED
        → EXECUTING → MONITORING → COMPLETED / FAILED
```

The first is authoritative for what is stored and allowed; the second describes the reasoning stages
of the decision-support layer. A proposal only becomes an approval request after it has been
validated and simulated by the deterministic core.

---

## 5. Emergency / disruption workflow

**When something goes wrong during an event:**

1. **Detect.** A disruption appears — from an operator, from an ingested condition, or from weather.
   It is recorded with its type, the entities it affects, and when it started.
2. **Bound the damage.** Only *declared, applied* operational effects change the twin. A disruption's
   severity label by itself changes nothing.
3. **Rehearse.** The disruption is applied to an isolated copy of the twin. The baseline and the
   disrupted world are simulated with the same engine so the impact is measured, not argued.
4. **Confirm the affected entities.** The result names the affected nodes and edges, and the
   timeline records when the disruption activated and (if applicable) resolved.
5. **Choose a response.** Candidate strategies are generated within bounds, respecting entities that
   are already locked by the disruption or locked by the operator.
6. **Simulate and rank.** Candidates that would break connectivity between an active entry and exit
   — or that exceed the change budget or bounds — are rejected with named reasons.
7. **Approve — or don't.** A coordinator approves; approval triggers execution and the change is
   recorded with its author and time.
8. **Monitor.** The activity log and execution status show what happened, and the twin can be
   re-simulated as conditions evolve.

**Rule:** disruption severity is never quietly converted into a capacity number, a probability or a
score. If it does not change a declared parameter, it does not change the simulation.

---

## 6. Operator roles and who may do what

| Role | Where it exists | May do |
| --- | --- | --- |
| **Coordinator** | Backend API | Approve or reject strategies (the only role that may); act on live state |
| **Organizer** | Backend API | Create and manage events, nodes, edges, disruptions, crowd and strategy inputs |
| **Visitor** | Backend API | Read-only access to permitted information |
| **Owner / Administrator** | Operator console (local account store) | Full console access; the owner also approves or declines new administrator accounts |

Identity is always resolved from stored records — a user cannot assert their own role or identity,
and approval is enforced by the server, not by the UI.

---

## 7. What the operator never has to do

- **Read the code.** Every journey above is available through the product's own interface.
- **Guess whether a number is real.** Live, what-if, fallback and unavailable are always
  distinguishable.
- **Wonder who approved something.** Approval authorship and timing are recorded.
- **Worry that a rehearsal broke the event.** Scenarios run on copies, and that isolation is
  enforced and tested.
