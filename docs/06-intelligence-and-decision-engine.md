# 06 — Intelligence & Decision Engine

EventFlow's intelligence is deliberately split into two halves that never blur into each other:

- a **deterministic computation core** that produces every number, and
- an **AI-assisted reasoning layer** that understands requests and explains results.

This split is the product's central claim: the things that must be reproducible are computed, and
the things that must be understandable are explained. Both are labelled for what they are.

```mermaid
flowchart TB
  Q[Operator question or live condition] --> DETERM[Deterministic core]
  Q --> AI[AI reasoning layer]
  AI -->|strategy proposal from a fixed catalog| DETERM
  DETERM -->|measured outcomes, metrics, events| AI
  DETERM --> R[Ranked, measured options]
  AI --> X[Explanation · recommendation wording · clarification]
  R --> DEC{Human decision}
  X --> DEC
  DEC -->|approve| EXEC[Execution + delivery]
  DEC -->|reject| Q
```

---

# Part 1 — The deterministic core

## 1.1 Digital twin

The venue becomes a **graph**: nodes are places people occupy (entrances, gates, zones, corridors,
transit hubs, exits) and edges are the directed connections between them. Each node has a holding
capacity (people) and a service rate (people per minute); each edge has a flow capacity (people per
minute) and a travel time (seconds).

The twin is validated on construction. Duplicate identities, unknown endpoints, impossible
capacities and contradictory edge definitions are rejected. This matters beyond tidiness: a graph
that passes validation is a graph whose simulation results can be trusted.

The twin keeps **three capacities apart**: the physical capacity of the place, the *operational*
capacity in force today (what a disruption or an operator decision has reduced it to), and the
service rate. Collapsing these is the most common way crowd models become misleading.

## 1.2 Crowd propagation

The crowd is modelled as aggregated groups, each with a population, a location, a destination, an
average speed and a route. Simulation advances in fixed timesteps and applies, in order:

1. **Movement along edges** — progress depends on the group's effective speed, which is reduced by
   how loaded the place it is heading *into* already is. Crowds slow down as they approach a full
   place; that is where accumulation comes from.
2. **Admission at the far end** — a group may only enter as many people as the destination has room
   for. Whatever cannot enter stays behind as a visible, waiting population fragment; people are
   never deleted to make the numbers work.
3. **Service at nodes** — each node converts waiting people into movement at a bounded rate per
   interval. Priority groups are served first, then arrival order. When the budget is exhausted, the
   rest queue.
4. **Routing** — a group follows its assigned route if it is still valid; otherwise, and only if the
   group is flexible, it is re-routed around congestion. Groups with a fixed route wait instead of
   being silently diverted.
5. **Blocking** — if a route, a node or an edge is closed, the group stops and accumulates waiting
   time. Blocked people are an outcome, not an error.

Nothing in this loop consults the wall clock, random numbers or unordered iteration. The loop is a
pure function of its inputs, which is what makes a scenario reproducible after the fact.

## 1.3 Capacity, congestion and queues

For every node and edge, at every step, the core compares what is happening against what is
supported:

- **Holding** — how many people a place is carrying versus its operational capacity.
- **Service** — how fast people are actually being processed versus the configured service rate.
- **Flow** — how many people per minute are crossing a connection versus its flow capacity.
- **Overflow** — the amount by which the measured value exceeds operational capacity.
- **Queue** — people accumulated because admission or service was limited.
- **Bottleneck** — a place that is over capacity, has a queue, or is at or above its service rate.
- **Load band** — `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`, derived from the utilization ratio against
  configured thresholds.

**Important honesty note:** the load/density band is derived from *utilization*, i.e. how close the
place is to its configured limit. It is not a physical people-per-square-metre measurement, and the
product does not present it as one.

## 1.4 Routing

Route selection minimises travel time, with current congestion as a bounded secondary cost, and
breaks ties deterministically so two runs of the same scenario always choose the same path. Edges
that are closed, blocked, or already saturated are not used. If no feasible route exists between a
start and a destination, that is an explicit result — and it is one of the reasons a proposed
strategy can be rejected.

## 1.5 Disruption handling

A disruption is an operational condition that changed the world: a closed gate, a blocked corridor,
reduced capacity, a restricted zone, increased travel time, an unavailable emergency exit, or bad
weather. The core applies disruptions and the operational effects that have been **applied** to a
copy of the twin.

Three rules keep this safe and explainable:

- **Severity is a label.** `LOW` / `MEDIUM` / `HIGH` / `CRITICAL` never becomes a capacity number, an
  occupancy value, a probability or a score. Only declared parameter changes move the model.
- **Reconciliation is restrictive and deterministic.** When several effects touch the same entity,
  the most restrictive outcome wins, and a closure cannot be undone by a later effect.
- **Application is isolated.** Disruption applied inside a scenario never leaks into live state, and
  the affected nodes and edges are reported explicitly in the result.

## 1.6 Scenario simulation (the sandbox)

A scenario is a named set of overrides — graph changes, crowd changes, disruptions, timing and
interventions — applied to a copy of the twin. Two things follow from that:

- **Safety:** a rehearsal cannot damage the event.
- **Comparability:** the baseline and the what-if run on the same engine with the same semantics, so
  the difference between them is a measurement rather than an opinion.

The sandbox also refuses impossible scenarios out loud: a captured-state baseline must name its
source, overrides must reference real entities, and interventions that the current engine cannot
honour are rejected with a reason instead of being ignored.

## 1.7 Optimization and ranking

Optimization in EventFlow is *simulation-based ranking*, not a black-box solve:

```mermaid
flowchart LR
  A[Bounded candidate changes] --> B[Validate each candidate]
  B -->|rejected| R[Named rejection reasons]
  B -->|feasible| C[Simulate the candidate in the sandbox]
  C --> D[Normalise the measured metrics]
  D --> E[Weighted objective]
  E --> F[Deterministic ranking]
  F --> G[Recommendation with its measured outcome]
```

- **Candidates** are bounded, explicit parameter changes drawn only from allowed levers (node
  capacity, edge capacity, node service rate, gate status, demand share) and never applied to
  entities that a disruption already controls or that the operator locked.
- **Feasibility** is checked before simulation: change budget, bounds, unknown entities, invalid
  parameter/target combinations, and — crucially — whether the change would leave an active entry
  without a route to an exit. Rejections carry a named reason, so a lost option is explainable.
- **The objective** is weighted and normalized across the candidate set: congestion, queue size,
  waiting time and travel time reduce the score; throughput increases it. Weights are explicit and
  validated (non-negative, not all zero).
- **Ranking** is deterministic with stable tie-breaks, so the same situation always produces the same
  ordering.

Because candidate *generation* is a boundary, the product can later be upgraded to a native
constraint solver without changing how results are evaluated or ranked. Today the shipping solver is
the deterministic fallback and identifies itself as such.

---

# Part 2 — The AI-assisted layer

## 2.1 What the AI is for

| Responsibility | Example |
| --- | --- |
| Understand the request | "The north gate queue is out of control" → intent: mitigate congestion at a specific gate |
| Extract entities | Which gate, which corridor, which crowd flow |
| Select candidate strategies | Choose from the approved strategy catalog rather than inventing an approach |
| Propose bounded parameters | Suggest values inside the allowed range for the chosen lever |
| Explain results | Turn engine metrics and comparison deltas into an operational narrative |
| Explain bottlenecks | Say *which* measured condition is driving the outcome, quoting the engine |
| Ask for clarification | When the request is ambiguous or essential input is missing |
| Draft communication | Turn an approved strategy into operator- and stakeholder-facing wording |

## 2.2 What the AI is forbidden to do

These are product rules, not prompt suggestions — outputs that violate them are rejected by
validation:

| Forbidden | Why |
| --- | --- |
| Invent numerical results | A fabricated crowd number can justify a dangerous decision |
| Perform authoritative capacity or congestion calculations | It would create a second, unverifiable source of truth |
| Override the deterministic engine | Two numbers for the same thing destroys trust and auditability |
| Override safety constraints | Safety limits are not negotiable by a language model |
| Claim an action was executed | Execution state is owned by the workflow, not the narrative |
| Fabricate missing information | The honest answer to missing data is "unavailable" |

Every AI proposal is returned with an explicit flag that it **requires deterministic validation**,
and then it is validated and simulated by the core before it can become an approval request.

## 2.3 Tool-calling architecture

The AI never touches the model directly. It works through a tool registry whose tools are the
engine's own capability boundaries — for example "simulate this candidate" and "compare these
results". The AI chooses *what to ask*; the tool returns engine numbers; the AI explains them. This
is what keeps the explanation grounded: it can only quote results it actually obtained.

## 2.4 Guardrails and fallback providers

- A guardrail layer validates structured AI output before it is used.
- Two providers sit behind one interface: a model-backed provider, and a deterministic/mock provider.
- When no model provider is configured — or a call fails — the product falls back to deterministic
  behaviour and labels it, rather than failing the workflow. Alert copy is a concrete example: the
  model may phrase it, but if the language service is unavailable the system produces deterministic
  copy so live-data recording is never blocked.

## 2.5 Priority policy — how competing objectives are ordered

When objectives conflict, the order is fixed and stated:

1. **Safety** — hard constraints (capacity, evacuation/exit availability, connectivity) cannot be
   traded away.
2. **Crowd reduction** — reduce congestion, queues and exposure.
3. **Cost** — prefer the intervention that achieves the outcome with less disruption and fewer
   resources.
4. **Visitor experience** — prefer options that preserve the experience once the above are satisfied.

The policy also defines what happens when a safety constraint cannot be satisfied: the product does
not silently relax it — the option is rejected or escalated to the human decision-maker.

## 2.6 Alerts (how attention is decided)

Alerts are produced from *measured transitions*, not from a static "score":

- utilization crossing the configured warning threshold,
- an entity becoming overloaded, and crossing back to normal,
- load band escalating to `HIGH`/`CRITICAL`, and clearing,
- a queue growing for consecutive intervals,
- a queue stalled at a node that cannot serve,
- arrivals and releases at sinks,
- disruption activation and resolution.

Each alert carries the entity, the measured value and the threshold that produced it, which is why
an operator can verify an alert instead of trusting it.

---

# Part 3 — Why both halves exist

| Need | Deterministic core | AI layer |
| --- | --- | --- |
| Reproducible numbers after an incident | **Required** | Cannot provide |
| Explaining a trade-off to a human under pressure | Cannot provide | **Required** |
| Defending a decision to a regulator | **Required** | Cannot provide |
| Turning a sentence into a structured request | Cannot provide | **Required** |
| Working when a language service is unavailable | **Required** | Degrades to deterministic copy |
| Ranking options consistently | **Required** | Explicitly forbidden from doing so |

The result is a system where a recommendation is *traceable*: the operator sees the strategy, the
change it makes, the simulated outcome, the constraints it respects, and the plain-language reason it
was suggested — and every number in that chain came from the same engine.

---

# Part 4 — Limits of the current intelligence

| Limit | Status |
| --- | --- |
| No native constraint solver (candidate generation is bounded and deterministic) | **PLANNED** upgrade behind the existing solver interface |
| No trained forecasting model; predictions are produced elsewhere and ingested, stored and served | **PARTIAL** — custom ML is explicitly deferred |
| AI usefulness depends on a configured model provider | **PARTIAL** — deterministic provider keeps the workflow functional |
| Weather and public signals are additional inputs, not new physics (the adapter only scales existing engine parameters) | By design |
| Automated (human-free) decisions | Deliberately **out of scope** |

Exact algorithms, fields, units and validation rules are in the reference contracts:
`docs/reference/engine/` (digital twin, crowd, disruption, prediction, optimization, simulation),
`docs/reference/strategy/` (strategy model, priority policy, decision workflow, state machine, AI
specification, strategy catalog).
