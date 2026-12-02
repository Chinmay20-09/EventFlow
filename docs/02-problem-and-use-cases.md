# 02 — Problem & Use Cases

## The problem in one paragraph

Large events concentrate tens of thousands of people into a small number of paths, gates and
transit links that each have a hard limit. Crowd safety incidents are therefore rarely caused by a
single unforeseen event: they are caused by **accumulation at a bottleneck while everyone is
looking somewhere else**. By the time crowding is visible on a camera, the operator has minutes and
very few choices left that are still reversible.

## Why crowd management at events is hard

| Challenge | What it actually looks like |
| --- | --- |
| **Capacity is invisible** | A corridor's real limit is people *per minute*, but the operator sees a video feed and a headcount — not a flow rate against a limit. |
| **Congestion is non-local** | Restricting the north gate to relieve a queue moves the problem to the east corridor ten minutes later. |
| **Decisions are one-way** | Closing a gate, opening an emergency exit or diverting arrivals cannot be "undone" in five minutes. |
| **Information is fragmented** | Radio reports, ticket scans, transport timetables, weather and staff observations live in different places, at different ages. |
| **Time pressure** | The useful decision window is short, and it is exactly when the operator is least able to analyse. |
| **Accountability** | After an incident, "we thought it would help" is not an answer. Someone must be able to show what was simulated, decided and executed. |

## Operational pain points

1. **Late detection of accumulation.** Queues grow silently behind a service bottleneck; the first
   strong signal is usually crowd pressure, not a number.
2. **No safe place to try a plan.** Trying a mitigation live risks creating the very incident the
   operator is trying to avoid. Without a sandbox, plans are argued, not tested.
3. **Single-option decisions.** The first plausible idea usually becomes the decision, because
   comparing alternatives requires effort nobody has during an event.
4. **Unexplainable tools.** A dashboard that says "high risk" without the measured values behind it
   cannot justify a legal, expensive or disruptive action.
5. **Confident-looking fake data.** Demo dashboards that invent numbers train operators to distrust
   the system exactly when it matters.
6. **No coordination record.** Transport partners, providers and travelers receive instructions that
   are inconsistent, late, or impossible to trace back to a decision.

## The current/manual approach

Today most events are managed with:

- **Static plans** written before the event (gate layouts, staffing rotas, evacuation maps).
- **Headcounts and camera feeds** interpreted by experienced staff.
- **Radio coordination** between gate staff, stewards and control rooms.
- **Spreadsheets** for rough capacity sums, typically at the level of "how many people fit", not
  "how fast people can pass".
- **Judgement under pressure** when conditions change.

Static plans assume the venue behaves as designed. Crowd incidents happen when the assumptions
break — a gate fails, a train is cancelled, rain compresses the crowd, or simply more people arrive
than the plan expected in a given window.

## Consequences of poor planning

| Consequence | Description |
| --- | --- |
| **Crowd crush risk** | Unrelieved accumulation at a bottleneck is the primary safety hazard. |
| **Reactive closures** | Decisions taken too late, under pressure, with no rehearsal. |
| **Cascading congestion** | Relief in one place becomes the cause of blockages elsewhere. |
| **Capacity left unused** | Under-used gates and corridors stay under-used because nobody can prove they help. |
| **Loss of trust** | Staff and partners stop following a control room whose advice is guesswork. |
| **No learning loop** | Without a record of what was predicted, decided and observed, the next event starts from zero. |

## What EventFlow changes

| Manual today | With EventFlow |
| --- | --- |
| "That gate looks busy." | Measured occupancy, utilization, queue size and density band per node, per timestep. |
| "Let's try closing the north gate." | The closure is simulated on an isolated copy, and the outcome delta is reported. |
| One idea becomes the plan. | Multiple bounded strategies are simulated and ranked by a weighted objective. |
| "Trust me, this is worse." | The comparison runs on the *same* engine with the *same* inputs, so the delta is measured. |
| A dashboard that guesses. | Every figure is engine output, ingested input, or an explicit "unavailable" state. |
| Nobody knows who approved what. | Approval is role-restricted and recorded, with an audit timeline. |

---

## Primary use cases

### 1. Pre-event capacity and bottleneck analysis — **IMPLEMENTED**
*Who:* organizer and crowd safety planning.
Model the venue, load the expected crowd, run the baseline simulation, and read the bottlenecks,
queues and utilization peaks before the event starts. *Value:* capacity problems are found while
layout and staffing can still change.

### 2. Disruption rehearsal — "what if this gate closes?" — **IMPLEMENTED**
*Who:* coordinator during planning and during the event.
Apply a closure, blocked corridor, reduced capacity, restricted zone or travel-time increase to an
isolated copy and observe how occupancy, queues and arrivals change. *Value:* the operator has a
rehearsed answer ready instead of inventing one under pressure.

### 3. Live congestion monitoring and alerting — **IMPLEMENTED**
*Who:* control room during the event.
Watch utilization, queues, flow and density bands per entity over time, and receive alerts when a
threshold is crossed, a queue grows repeatedly, or a bottleneck escalates or clears.
*Value:* warnings arrive while there is still a decision to make.

### 4. Mitigation strategy testing before approval — **IMPLEMENTED**
*Who:* coordinator.
Generate bounded candidate strategies (capacity, throughput, gate status, demand share), simulate
each one, rank them, and choose. Nothing is applied until approval. *Value:* the decision is
evidence-based and reversible up to the approval moment.

### 5. Weather-driven what-if — **IMPLEMENTED**
*Who:* organizer/coordinator.
Live weather becomes a scenario (restricted edges, reduced capacity, longer travel times) and is
compared against the no-weather baseline, with live public signals as context.
*Value:* an external condition the operator cannot control is turned into a quantified, comparable
operational effect. *Boundary:* this affects the simulated twin; it never mutates a live event.

### 6. Approved response delivery — **IMPLEMENTED** (requires a connected orchestrator)
*Who:* coordination team after approval.
An approved strategy becomes role-specific directives for transportation, hospitality/providers and
travelers, with delivery status, from a recorded decision. *Value:* everyone acts on one approved
plan.

---

## Secondary use cases

| Use case | Status | Notes |
| --- | --- | --- |
| Emergency/evacuation rehearsal (exit unavailable, reduced throughput) | **IMPLEMENTED** in the engine; scenario-level in the console | The engine models closed nodes/edges and unroutable groups explicitly. |
| Post-event review and reporting | **IMPLEMENTED** | Audit timeline of incidents, simulations, approvals and delivery. |
| Multi-event comparison ("how did this venue behave last time?") | **PLANNED** | Requires historical storage and a comparison view. |
| Traveler-facing warnings and routes | **PLANNED** | Directives for travelers exist; a traveler app does not. |
| Predictive congestion forecasting with a trained model | **PARTIAL** | Prediction ingestion, storage and a forecast read-model exist; the values come from an external producer, and no trained model ships in this repository. |
| Automated (no-human) response | **Deliberately out of scope** | Approval by a human is a product rule, not a limitation. |

---

## Example scenarios

**Scenario A — Gate failure at a music festival.**
Doors open; arrivals concentrate at the north gate. A gate mechanism fails and its capacity drops.
*Manual result:* stewards improvise a queue and radio for help.
*EventFlow:* the failure becomes a reduced-capacity disruption, the sandbox shows the queue growing
at the north gate and pressure rising in the east corridor, and two candidate strategies are
simulated and ranked — one that rebalances arrivals and one that reopens throughput at the east
corridor.

**Scenario B — Heavy rain during an outdoor event.**
*Manual result:* staff guess how much rain matters and start closing things.
*EventFlow:* live rainfall is classified into a severity band; exposed edges get longer travel times
and reduced capacity; the baseline and the weather world are simulated with the same engine and the
comparison is shown, with the AI layer explaining the numbers and labelling its own confidence.

**Scenario C — Transit disruption.** *PARTIAL.* Transport-driven disruptions can be modelled as
disruption inputs; automatically ingesting a live transport operator's feed is not implemented.

**Scenario D — Peak arrival surge.** *IMPLEMENTED.* Load a larger crowd into the same venue and
compare the baseline against the surge to find the first entity that breaks and when.

---

## Stakeholders

| Stakeholder | What they care about | What EventFlow gives them |
| --- | --- | --- |
| **Operations coordinator** | Acting correctly under time pressure; being able to justify the call | Ranked simulated options, constraints respected, recorded approval |
| **Event organizer** | Reputation, safety, cost, guest experience | A single view of pressure points and a defensible decision trail |
| **Crowd safety / security lead** | Where crowding will build, and how early | Congestion, queue and bottleneck alerts with measured values |
| **Venue operator** | Using fixed capacity better | Evidence for re-opening a gate/corridor instead of opinion |
| **Transport provider** | Clear instructions and timing | Role-scoped directives from an approved response |
| **Providers (hospitality, services)** | Knowing what is coming | Same approved plan, delivered with status |
| **Travelers** | Where not to go, and how to leave | Traveler directives exist today; a traveler app is **PLANNED** |
| **Regulators / evaluators** | Safety process, evidence, reproducibility | Deterministic runs, contracts, tests, audit trail |

---

## Where this document stops

This document explains *why the product exists and who has the problem*. For what the product can
actually do today, including the exact inputs and outputs of each capability, see
[03 — Product Capabilities](03-product-capabilities.md). For the operational walkthrough, see
[04 — User Journeys & Workflows](04-user-journeys-and-workflows.md).
