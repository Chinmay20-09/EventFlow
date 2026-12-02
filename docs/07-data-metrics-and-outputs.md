# 07 — Data, Metrics & Outputs

This document explains **what EventFlow measures, what it produces, and how each number influences a
decision**. Field-level schemas and exact contracts are in `docs/reference/`; this is the product
view.

## 1. The three kinds of data

Keeping these apart is the reason the product can be trusted.

| Kind | Examples | How it is treated |
| --- | --- | --- |
| **Configured** | capacities, service rates, travel times, thresholds, weights, timesteps | Set by an operator or an administrator; validated on entry; versioned with the event |
| **Measured** | occupancy, queues, flow, utilization, arrival counts, waiting and travel times | Produced only by the simulation engine or ingested from a validated source; never invented by a UI or a language model |
| **Contextual** | weather readings, public social signals, provider/transport information | Presented as evidence with a visible provenance badge; **never** modifies engine mathematics |

## 2. Inputs the product consumes

| Input | Units / form | Comes from |
| --- | --- | --- |
| Event identity and time window | ids, names, ISO 8601 timestamps | Operator / API |
| Venue geography | latitude/longitude, bounds, centre, zoom | Operator / map |
| Nodes | type, capacity (**people**), service rate (**people/minute**), status | Operator / API |
| Edges | endpoints, distance (**metres**), baseline and current travel time (**seconds**), flow capacity (**people/minute**), status | Operator / API / routing service |
| Active entries and exits | node references | Operator / API |
| Crowd groups | population (**people**), location, destination, average speed (**m/s**), route and flexibility, priority, accumulated waiting/travel time | Simulation inputs / ingestion |
| Simulation parameters | duration (**seconds**), timestep (**seconds**), thresholds, slowdown coefficients, load bands, start time, seed | Scenario definition / configuration |
| Disruptions | type, affected entities, severity label, lifecycle status, timing, declared operational effects | Operator / ingestion / weather adapter |
| Predictions | predicted value, horizon, confidence, forecast points | External producer, ingested and stored |
| Weather | temperature, precipitation, wind, condition | Live weather service, with a labelled fallback |
| Public signals | text, source, relevance | Public timeline / configured feed |
| Weights and policy | objective weights, priority order, alert threshold, capacity assumptions | Configuration / operator settings |

## 3. Metrics per node

Every node is measured at every simulation step.

| Metric | Meaning | Why it matters | How it influences decisions |
| --- | --- | --- | --- |
| **Physical capacity** | The place's designed holding limit, in people | The absolute limit nobody can exceed safely | Defines the ceiling; a request to exceed it is invalid |
| **Operational capacity** | The effective holding limit in force right now (disruptions or decisions can reduce it) | The limit the crowd actually experiences today | The denominator of utilization; reduced by disruptions and changed by strategies |
| **Occupancy** | People currently at the place | The raw crowding fact | Drives overload, overflow and alerts |
| **Inflow / outflow** | People entering/leaving per minute over the interval | Shows whether a place is filling or draining | Distinguishes "busy" from "getting worse" |
| **Holding utilization** | Occupancy ÷ operational capacity (dimensionless) | How close the place is to its effective limit | Primary congestion signal; crossing the warning threshold raises an alert |
| **Service utilization** | Actual throughput ÷ service rate | Whether the place is processing people at its limit | Explains queues that form even when occupancy looks acceptable |
| **Queue size** | People waiting because admission or service was limited | The leading indicator of a crowding incident | Drives queue alerts, the queue-growth metric and queue-weighted objectives |
| **Overflow** | How far over operational capacity the place is | Quantifies the safety margin already lost | Flags capacity violations in scenario comparisons |
| **Bottleneck** | True when overloaded, queueing, or at/over the service rate | Points at where the flow is being limited | Directs operator attention; a target for strategy generation |
| **Load / density band** | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL`, derived from the utilization ratio | A human-readable severity band | Escalation and clearing events; map highlighting |

> The band is a **utilization-derived** band, not a physical people-per-square-metre density. The
> product does not claim otherwise.

## 4. Metrics per edge

| Metric | Meaning | Why it matters |
| --- | --- | --- |
| **Physical / operational capacity** | Design flow limit vs today's effective flow limit (**people/minute**) | A connection can be the real bottleneck even when both ends look fine |
| **Occupancy** | People currently on the connection | Long dwell on a connection is itself a hazard |
| **Flow** | People crossing per minute | Whether the connection is moving people or holding them |
| **Flow utilization** | Flow ÷ operational capacity (dimensionless) | The connection's congestion signal |
| **Overflow** | How far flow exceeds capacity | Quantifies how badly a link is oversubscribed |
| **Bottleneck** | True when overloaded or at/over capacity | Marks the link as a limiting factor |
| **Travel time policy** | Baseline vs current traversal time (**seconds**) | Disruptions and weather change time, not just capacity |
| **Load / density band** | Band derived from flow utilization | Used for escalating/clearing alerts and map state |

## 5. Crowd group state

| Metric | Meaning |
| --- | --- |
| **Population** | People in the group at this moment |
| **State** | `WAITING`, `MOVING`, `DIVERTED`, `STOPPED`, `ARRIVED` |
| **Location** | A node, or a position on an edge with progress 0–1 |
| **Progress** | How far along the current edge the group is |
| **Waiting time** | Time accumulated not moving (queueing, blocked, or stopped) |
| **Travel time** | Time accumulated actually moving |
| **Movement rate** | How fast people are crossing the current connection |
| **Assigned route** | The edges the group is currently following |
| **Route flexibility** | Whether the group may be re-routed around congestion |

`STOPPED` is a real, visible state: it means people could not proceed because of a closure, a
blocked route or a full destination. It is never used to hide lost population.

## 6. Run-level metrics (the headline numbers)

| Metric | Meaning (unit) | Why it matters |
| --- | --- | --- |
| **Population** | People still in the venue at the end (**people**) | The crowd that has not cleared |
| **Arrived population** | People who reached their destination (**people**) | The primary "did the crowd clear" measure |
| **Stranded population** | People not arrived at the end (**people**) | A compatibility name for *not yet arrived*, not documented permanent stranding |
| **Diverted population** | People re-routed (**people**) | Shows how much route adaptation happened |
| **Throughput** | Arrivals per minute (**people/minute**) | Delivery rate of the whole event |
| **Peak occupancy** | Highest occupancy reached (**people**) | Worst-case crowding |
| **Peak flow** | Highest flow reached (**people/minute**) | Worst-case load on a connection |
| **Peak congestion / peak utilization** | Highest utilization ratio reached (dimensionless) | The closest the venue came to its limits |
| **Peak queue** | Largest queue reached (**people**) | The biggest accumulation |
| **Waiting time** | Population-weighted mean waiting (**seconds**) | Experience and delay cost of the situation |
| **Travel time** | Population-weighted mean moving time (**seconds**) | How long movement actually took |
| **Estimated delay** | Population-weighted mean waiting time (**seconds**) | The headline "how much time did this cost" number |
| **Duration** | Simulated horizon (**seconds**) | Bounds every comparison |
| **Capacity utilization** | Highest utilization ratio across the run | A single indicator for the whole venue |

## 7. Scoped metrics (values tied to an entity and an aggregation)

Outputs are not only totals: the product reports metrics *scoped* to an entity with an explicit
aggregation rule, so "occupancy = 4,120" can always be read as "the peak at node X".

| Scope | Metric | Aggregation | Unit |
| --- | --- | --- | --- |
| Event | population | FINAL | people |
| Event | arrived population | SUM | people |
| Event | throughput | MEAN | people/minute |
| Event | duration | FINAL | seconds |
| Node | occupancy | PEAK | people |
| Node | queue size | PEAK | people |
| Node | capacity utilization | PEAK | dimensionless |

Stating the aggregation rule is what stops two screens from disagreeing about the same number.

## 8. Events and warnings

Every noteworthy transition is emitted as a timestamped event, and some also raise a warning.

| Event / warning | Raised when | Operator meaning |
| --- | --- | --- |
| Threshold crossed | Utilization crosses the configured warning threshold | "Get ahead of this" |
| Overload / overload cleared | An entity goes over capacity / comes back | "This place is over its limit" / "it recovered" |
| High density / density cleared | Load band reaches `HIGH`/`CRITICAL` / leaves it | Escalation and relief |
| Queue increasing | A queue grows for consecutive intervals | Accumulation, not a spike |
| Queue stalled | A queue persists where service cannot drain it | A hard bottleneck |
| Arrival / sink release | A group reaches its destination / is released at an exit | Progress accounting |
| Disruption activated / resolved | A disruption enters or leaves the active window | What changed and when |
| Warning codes | Threshold approaching, queue stalled, queue increasing | Machine-readable alert classification |

## 9. Scenario comparison outputs

| Output | Meaning |
| --- | --- |
| Baseline scenario identity | What the comparison is measured against |
| Per-scenario result | A full, self-contained result for each scenario |
| Arrived-population delta | How many more/fewer people reached their destination |
| Estimated-delay delta | How much less/more waiting time the crowd absorbed |
| Affected nodes and edges | Exactly which entities the disruption touched |
| Validity/compatibility warnings | When runs are not comparable, the product says so instead of ranking them as if they were |

## 10. Strategy and optimization outputs

| Output | Meaning |
| --- | --- |
| Candidate identity | A stable name for the option |
| Proposed changes | Target entity, parameter, previous value, proposed value |
| Feasibility + rejection reasons | Whether it can be applied, and precisely why not when it cannot |
| Simulated metrics | The measured outcome of that candidate |
| Objective value | The weighted, normalized score used for ranking |
| Ranked list | Feasible candidates in deterministic order |
| Weights and solver identity | Which objective weights were used, and whether the result came from the deterministic solver or an external adapter |
| Result status | `COMPLETED`, or `NO_FEASIBLE_CANDIDATES` — a real, explainable outcome rather than an empty list |

## 11. Outputs the operator actually sees

| Output | Where | Built from |
| --- | --- | --- |
| Live venue map with node/edge state | Live Map; command center Overview | Twin + latest metrics |
| Node/zone detail (occupancy, utilization, queue, congestion band) | Maps, Crowd Monitor | Per-entity metrics |
| Alerts list with measured values and thresholds | Overview alerts panel; Updates | Events and warnings |
| Forecast cards and chart | Predictions; forecast endpoint | Stored predictions composed into a read model |
| Recommendation with reasoning | Predictions/strategies | Ranked candidates + explanation |
| Baseline vs what-if comparison | Weather digital-twin panel | Two isolated engine runs + deltas |
| Sandbox preview per strategy | Sandbox and review modals | Candidate simulation results |
| Execution status and progress | Execution panel | Workflow state |
| Activity/audit timeline | Activity log; Reports | Recorded incidents, simulations, approvals, delivery |
| Stakeholder directives and delivery status | Updates | Approved response + directives |
| Exportable report | Reports | Audit records |

## 12. Provenance and labelling (why a number can be trusted)

| Label | Applied to |
| --- | --- |
| **LIVE** | Data fetched from a live source in this session |
| **DEMO FALLBACK / DEMO DATA** | A deterministic substitute used when a live source fails, always shown with the reason |
| **WHAT-IF** | A value chosen by the operator for a rehearsal, never shown as live |
| **MOCK / DEGRADED** | Results from a documented mock adapter, marked as such |
| **UNAVAILABLE / DISCONNECTED** | Missing data or an unreachable service — never replaced by an invented figure |

## 13. Reproducibility of outputs

- The same inputs produce the same outputs: no wall clock, no randomness, no unordered iteration,
  stable tie-breaks in ranking and routing.
- Ordering of entities, results and rankings is deterministic, so diffs between runs are meaningful.
- Simulation results are stored separately from live operational state, so a simulated outcome can
  never be mistaken for something that happened.
- Comparisons state their baseline and refuse to treat incompatible runs as equivalent.
- Every externally supplied value (prediction, weather, signal) is stored and displayed with its
  source and its own confidence or provenance label.

Exact field names, units and validation rules: `docs/reference/engine/` and `docs/reference/backend/`.
