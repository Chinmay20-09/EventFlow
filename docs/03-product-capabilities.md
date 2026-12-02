# 03 — Product Capabilities

This document describes **what EventFlow can do today**. Each capability states what it does, why it
matters, what it consumes, what it produces and how it helps the operator.

Status labels are used consistently across all documents: **IMPLEMENTED**, **PARTIAL** (works with a
documented boundary), **PLANNED**.

---

## 1. Event & venue modelling — **IMPLEMENTED**

**What it does.** Creates the event and builds its digital twin — the graph of places and
connections people move through.

**Why it matters.** Every number the product produces depends on this model being right. Modelling
is therefore validated, not free-form.

**Input.** Event identity, name and time window; venue location and map framing; nodes: id, label,
type (entrance, gate, zone, corridor, transit, exit), coordinates, holding capacity (people),
service rate (people/minute), operational status; edges: endpoints, distance, baseline travel time,
current travel time, flow capacity (people/minute), status; and which nodes are active entries and
exits.

**Output.** A validated digital twin: ordered nodes and edges with normalised status, plus explicit
active entry/exit sets.

**How it helps the operator.** The venue becomes something the system can reason about and simulate,
using the same units the operator thinks in — people, people per minute, seconds.

**Validation the operator gets for free (rejected on input):** duplicate or empty ids, edges with
unknown endpoints, non-finite or non-positive distances/times, operational capacity above physical
capacity, duplicate representations of the same physical edge, and unknown or invalid active entry
and exit nodes.

---

## 2. Crowd modelling — **IMPLEMENTED**

**What it does.** Represents the crowd as aggregated groups rather than individual agents, each with
a location, a destination, an average speed and a route preference.

**Why it matters.** Event-scale crowds are tens of thousands of people. Aggregate groups make the
simulation fast, deterministic and explainable, while still producing per-entity occupancy, queues
and flow.

**Input.** Groups with population, current location (a node, or a position along an edge with
progress 0–1), destination, average speed, optional assigned route, route flexibility
(`FLEXIBLE` or fixed), priority, and any already-accumulated waiting/travel time.

**Output.** A group state per simulation step: where the group is, what it is doing
(`WAITING`, `MOVING`, `DIVERTED`, `STOPPED`, `ARRIVED`), its remaining travel time, and its
accumulated waiting and travel time.

**How it helps the operator.** The crowd behaves as a population with momentum, so "close this
gate" produces a realistic accumulation behind the closure instead of an instant, impossible
rearrangement.

---

## 3. Crowd simulation — **IMPLEMENTED**

**What it does.** Advances the crowd through the digital twin in fixed timesteps, applying
admission limits, service rates, slowdown under load and re-routing.

**Why it matters.** This is the product's evidence machine. Every headline number — congestion,
queue, arrived population, delay — is produced here.

**Input.** The digital twin, the crowd groups, and parameters: duration, timestep, utilization
warning threshold, slowdown coefficient and start utilization, minimum speed factor, density bands,
queue-warning intervals, simulated start time, seed.

**Output.** A full result: per-step node and edge metrics, per-step crowd state, run-level metrics,
scoped metrics, a timeline of events, warnings, bottlenecks, capacity violations, affected entities,
arrived and stranded population, plus an estimator for delay.

**How it works, in product terms.**

- Time advances in fixed steps (default 15 s over a default 10-minute horizon).
- People move along edges at a speed reduced by how loaded the *downstream* node is — crowds slow
  down as they approach a full place.
- Crossing an edge is limited by the edge's flow capacity and by how much room is left at the
  destination; a group that cannot fully cross leaves a fragment behind rather than losing people.
- At a node, service is treated as a queue: capacity per minute is a hard budget, priority is
  respected first, and everyone else accumulates in the queue.
- When a route is blocked or closed, groups **stop and wait visibly** — they are never silently
  deleted from the population.
- The same input always produces the same result (no wall clock, no randomness, no unordered
  iteration).

---

## 4. Capacity, occupancy & utilization analysis — **IMPLEMENTED**

**What it does.** Compares what is happening against what the venue can physically and operationally
support, for every node and edge.

**Why it matters.** "Too many people" is only meaningful relative to capacity. The product keeps
three different capacities apart on purpose: physical capacity, operational capacity (today's
effective limit) and throughput (service rate).

**Input.** Occupancy, inflow and outflow over the interval, queue size and flow from the simulation.

**Output.** Per entity per step: physical capacity, operational capacity, current occupancy, inflow,
outflow, utilization, queue size, overflow, bottleneck flag, and load/density band
(`LOW`/`MEDIUM`/`HIGH`/`CRITICAL`).

**How it helps the operator.** It answers the operational question directly — *how close is this
place to its limit, and is it already over it* — and shows it in a consistent unit for every part of
the venue. See [07 — Data, Metrics & Outputs](07-data-metrics-and-outputs.md) for definitions.

---

## 5. Queue & bottleneck detection — **IMPLEMENTED**

**What it does.** Identifies where people are waiting rather than moving, and when a place has
become a limiting factor.

**Why it matters.** Queues are the leading indicator of crowding, and they are invisible in a simple
headcount.

**Input.** Per-entity occupancy and flow versus capacity, queue size, service utilization.

**Output.** Queue size per node, a bottleneck flag, and events when a queue grows repeatedly, when a
node with no service rate stalls a queue, and when a bottleneck escalates or clears.

**How it helps the operator.** Attention is directed to the entity that is actually limiting flow,
instead of to the busiest-looking part of the venue.

---

## 6. Route analysis & re-routing — **IMPLEMENTED**

**What it does.** Finds the fastest feasible route through the venue, and re-routes people around
congestion when their route flexibility allows it.

**Why it matters.** Route choice determines whether a crowd distributes across capacity or piles
into one link.

**Input.** The digital twin, a start node, a destination, and current edge usage.

**Output.** An ordered list of edges that reaches the destination, or an explicit "no route" result;
plus a `DIVERTED` state for groups that were re-routed away from their preference.

**How it works, in product terms.** The route search minimises travel time, with congestion as a
bounded secondary cost, and breaks ties deterministically (by distance, then by path, then by id).
Edges that are closed, blocked, or already at their capacity are not used. Groups with a fixed route
are never silently re-routed; they wait or stop instead.

**How it helps the operator.** The simulated crowd behaves like a real crowd — it finds another way
if there is one, and otherwise it queues — which is what makes "open the east corridor" a testable
question.

---

## 7. Disruption simulation — **IMPLEMENTED**

**What it does.** Changes the operating world — a gate closes, a corridor is blocked, capacity is
reduced, a zone is restricted, travel gets slower, an exit is unavailable — and re-runs the
simulation in isolation.

**Why it matters.** Disruption is the reason operators need this product at all.

**Input.** Disruption records: type, affected nodes/edges, optional severity (`LOW`, `MEDIUM`,
`HIGH`, `CRITICAL`), lifecycle status (`DETECTED`, `ACTIVE`, `RESOLVED`), timing (start, expected
duration, detection/resolution), optional capacity, restriction tag or travel-time change, and
declared operational effects (target, parameter, previous/proposed/applied value, status).

**Output.** A modified graph inside the scenario, plus `affectedNodes` / `affectedEdges` in the
result, and timeline events when a disruption activates or resolves.

**Product rules that matter:**

- **Severity is metadata only.** It is never converted into a capacity number, an occupancy value,
  a probability or a score. Only declared operational effects change behaviour.
- **Only applied effects act.** An effect must be marked applied (with a value) before the engine
  honours it; proposed, rejected and superseded effects do not change the twin.
- **Reconciliation is deterministic and restrictive.** When several effects touch the same target,
  the most restrictive value wins, and a closure cannot be undone by a later effect.
- **Simulation is isolated.** Disruptions applied to a scenario never modify the live twin.

The canonical types are `BLOCKED_CORRIDOR`, `CLOSED_GATE`, `REDUCED_CAPACITY`,
`INCREASED_TRAVEL_TIME`, `RESTRICTED_ZONE` and `EMERGENCY_EXIT_UNAVAILABLE`, plus the weather type
`WEATHER_EVENT` used by the weather digital twin. Effect targets are validated against the scenario
graph before anything runs.

**How it helps the operator.** The operator can rehearse the exact failure they are worried about
and see the consequence, without touching the event.

---

## 8. Scenario sandbox & baseline comparison — **IMPLEMENTED**

**What it does.** Runs a named scenario against a copy of the digital twin, and can compare several
scenarios against each other.

**Why it matters.** It is the difference between "this should help" and "this measured 12% less
congestion".

**Input.** A scenario (identity, start time, duration, step size, baseline choice, graph overrides,
crowd overrides, disruption overrides, interventions) plus the base twin and crowd.

**Output.** A complete simulation result tagged with the scenario identity, and for comparison: the
baseline scenario, each result, and per-scenario deltas for arrived population and estimated delay.

**Product rules that matter:** the live twin is copied, never mutated; overrides are validated
(unknown targets, invalid values and impossible parameter/target combinations are rejected); a
`CAPTURED_STATE` baseline must name the state it is captured from; and unsupported interventions
(for example demand rebalancing that requires entrance-generated demand) are refused explicitly
rather than silently ignored.

**How it helps the operator.** Everything can be tested first, and nothing tested can leak into the
live event.

---

## 9. Strategy generation — **IMPLEMENTED**

**What it does.** Turns "we need to do something about the north gate" into a bounded, explicit set
of parameter changes that can be simulated.

**Why it matters.** An unconstrained idea cannot be evaluated, and an unbounded change cannot be
approved responsibly.

**Input.** The current digital twin, the allowed decision levers (node capacity, edge capacity, node
throughput, gate status, demand share), bounds (minimum capacity/throughput per entity), a maximum
candidate budget, and the entities that are off-limits because a disruption is already acting on
them or because the operator locked them.

**Output.** Candidates, each with an identity, the list of proposed changes (target, parameter,
previous value, proposed value), a feasibility flag and rejection reasons; plus, when tied to the
strategy model, intent, objectives, triggers, constraints and expected effects.

**How it helps the operator.** The product proposes changes in units the operator controls, states
what each change costs and what it is expected to achieve, and refuses to propose things it cannot
justify.

---

## 10. Optimization & ranking — **IMPLEMENTED** (deterministic solver; native OR-Tools **PLANNED**)

**What it does.** Simulates every candidate and ranks the candidates by their *measured* outcome
rather than their description.

**Why it matters.** The best-sounding strategy is often not the best-performing one.

**Input.** Candidates, the crowd, the twin, simulation parameters, and weights for the objective
terms (congestion, queue size, waiting time, travel time, throughput).

**Output.** A ranked list of feasible candidates with their measured metrics and objective values, a
list of rejected candidates with reasons, the weights used, and the identity of the solver that
produced them (deterministic fallback or external adapter).

**How it works, in product terms.** Each candidate is simulated; the resulting metrics are
normalised across the candidate set; the weighted objective is scored (with throughput contributing
positively, i.e. subtracting from cost); candidates are ordered deterministically with stable
tie-breaks. A candidate that changes a locked entity, exceeds the change budget, requests an
invalid parameter, goes out of bounds, or removes the only route between an active entry and exit is
rejected with a named reason instead of being silently dropped.

**How it helps the operator.** The operator sees a defensible ranking, and — importantly — *why* the
options that lost were rejected.

---

## 11. Alerts — **IMPLEMENTED**

**What it does.** Raises attention-worthy events during a run, and can turn them into operator-facing
alert text.

**Why it matters.** A dashboard is read occasionally; an alert is a call to act.

**Input.** Per-step metrics, the utilization warning threshold, and queue-warning intervals.

**Output.** Events and warnings covering: threshold crossings, overload and clearing, high density
and clearing, queue growth over consecutive intervals, stalled queues at nodes with no service rate,
arrivals and sink releases, and disruption activation/resolution. Blocked and stopped groups are
visible in the crowd state of every step rather than as a separate alert type.

**Product rule that matters:** the AI may *phrase* an alert, but it never computes the underlying
distance, ratio, path or threshold, and if the language provider is unavailable the alert falls back
to deterministic copy rather than disappearing.

**How it helps the operator.** Warnings arrive with the measured value, the threshold and the entity
that triggered them, so they can be verified rather than trusted.

---

## 12. AI-assisted decision support — **PARTIAL** (interface implemented; answers depend on a configured provider)

**What it does.** Interprets operator intent, selects candidate strategies from a fixed catalog,
explains simulation results in operator language, and drafts recommendations.

**Why it matters.** The engine produces numbers; decisions are made by people who need those numbers
translated into an operational choice.

**Input.** The operator's request, the current context (event, crowd metrics, risk, the strategy
catalog, organizer preferences) and tool results (simulation outcomes).

**Output.** A structured response: intent, explanation, selected strategy and parameters, reasoning,
optional clarification question, and an explicit `requires_p1_validation` flag.

**Hard boundaries, enforced in the product.** The AI may not invent numerical results, perform
authoritative capacity calculations, override the deterministic engine, override safety constraints,
claim an action was executed, or fabricate missing information. Every AI proposal is revalidated and
re-simulated by the deterministic core before it can become a recommendation.

**Status detail.** The AI layer exists in the repository with a model-backed provider and a
mock/deterministic provider, plus guardrails that validate output. Its usefulness in a live demo
depends on a model provider being configured; without one, the deterministic path is used and is
labelled as such.

---

## 13. Recommendation, approval & execution — **IMPLEMENTED**

**What it does.** Moves a simulated strategy through approval to execution, with role-restricted
authority and a recorded trail.

**Why it matters.** This is the safety and accountability boundary of the whole product.

**Input.** A strategy set with its simulation result, and an authenticated user identity with a role
(`COORDINATOR`, `ORGANIZER`, `VISITOR`).

**Output.** A state transition (simulated → approved or rejected → executed/completed/failed), an
approval record with the actor and time, and an execution record.

**Product rules that matter.** Approval and rejection are coordinator-only; execution is triggered by
approval rather than by a separate endpoint; duplicate execution is prevented; records are never hard
deleted; there is no generic "set any state" endpoint; and there is no automatic retry after a
failed execution.

**How it helps the operator.** The product cannot silently act. Every change to the live world is
traceable to a named human and a simulated result.

---

## 14. Operational delivery & coordination — **IMPLEMENTED** (requires the connected orchestrator service)

**What it does.** After approval, turns the strategy into directives for the stakeholders who have
to act — transportation, hospitality/providers and travelers — and tracks delivery.

**Why it matters.** A decision that is not communicated is not executed.

**Input.** An approved response and its directives, each with a group, message, actions and optional
destination.

**Output.** Per-group delivery status (not sent / sent / live), a description of who received what,
and the approved response's expected impact.

**How it helps the operator.** Coordination becomes part of the same recorded decision instead of a
separate phone-call process.

---

## 15. Visualization — **IMPLEMENTED**

**What it does.** Makes the twin, the crowd and the decision legible at a glance.

**Available surfaces:**

| Surface | Content |
| --- | --- |
| **Live map** | Venue geography, nodes and routes, saved framing, live node information |
| **Crowd & capacity views** | Occupancy, utilization, queue and congestion per entity |
| **Digital-twin panel** | Weather card, venue map, what-if control, baseline-vs-what-if comparison, AI impact analysis, live public signals |
| **Forecast view** | Forecast cards and a short-horizon chart for the event |
| **Recommendations & strategy views** | Candidate strategies, their constraints, ranking and recommended option |
| **Execution & activity views** | Execution progress, status and a chronological activity log |
| **Delivery view** | Approved response, per-group directives and delivery status |
| **Reports view** | Incident/decision audit timeline with export |

**Product rule that matters:** each visual distinguishes measured data from derived labels from
unavailable data; a disconnected service shows its real state rather than a plausible placeholder.

---

## 16. Weather-driven digital twin — **IMPLEMENTED**

**What it does.** Brings live weather into the product as an operational scenario, and quantifies its
effect on the crowd using the same engine.

**Why it matters.** Weather is the most common external condition operators cannot control, and its
effect on flow and capacity is real but easy to over- or under-estimate.

**Input.** Live weather (temperature, precipitation, wind, condition) at the venue, a rainfall
what-if value chosen by the operator, live public signals as context, and the venue twin.

**Output.** A labelled weather snapshot; a disruption plus travel-time/capacity overrides derived
from rainfall bands; two isolated engine runs (baseline and what-if); measured deltas; a map of
affected edges and congested nodes; and an AI impact analysis with labelled confidence.

**Product rules that matter:** the weather adapter only scales *existing* engine parameters (no new
physics); the what-if runs are scenario copies, so the live state is untouched; and every data source
carries a visible provenance badge — live, demo fallback, or what-if.

---

## 17. Public-signal awareness — **IMPLEMENTED**

**What it does.** Collects public/free-text signals (for example a public weather timeline) as
*context* for the operator and the AI narrative.

**Why it matters.** Human observations often reveal a developing situation before structured data
does.

**Output.** Classified signals with a relevance score, plus the source and a live/demo badge.

**Product rule that matters:** social and public text never modifies engine mathematics. It is
contextual evidence only.

---

## Capability summary

```mermaid
flowchart TB
  subgraph Model["Model the event"]
    A1[Event & venue] --> A2[Digital twin]
    A3[Crowd groups] --> A2
  end
  subgraph Understand["Understand the pressure"]
    B1[Simulate] --> B2[Capacity, occupancy, utilization]
    B2 --> B3[Queues, bottlenecks, congestion]
    B3 --> B4[Alerts]
  end
  subgraph Predict["Change the world"]
    C1[Disruptions] --> C2[Scenario sandbox]
    C2 --> C3[Baseline vs what-if comparison]
    C4[Weather & public signals] --> C2
  end
  subgraph Decide["Decide"]
    D1[Strategy candidates] --> D2[Simulate each candidate]
    D2 --> D3[Optimization & ranking]
    D3 --> D4[Recommendations]
    D5[AI explanation] -.explains.-> D4
  end
  subgraph Act["Act safely"]
    E1{Operator approval} --> E2[Execution]
    E2 --> E3[Stakeholder delivery]
    E4[Audit & reports]
  end
  Model --> Understand --> Predict --> Decide --> Act
```
