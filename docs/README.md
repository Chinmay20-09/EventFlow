# EventFlow Documentation

EventFlow is a crowd-flow **decision-support system** for large events. It turns a venue into a
simulatable digital twin, measures crowd pressure against capacity, tests mitigation strategies in
a sandbox before anything touches the real event, and hands ranked, explained options to a human
operator to approve.

This folder is organised **product first**. If you have never seen EventFlow, read documents
01 → 10 in order; they are written for judges, event operators, evaluators and stakeholders and
never require reading source code.

```
docs/
  01-product-overview.md              What EventFlow is and why it matters
  02-problem-and-use-cases.md         The operational problem and who has it
  03-product-capabilities.md          What the product can actually do today
  04-user-journeys-and-workflows.md   How an operator uses it, step by step
  05-system-architecture.md           The parts of the system and how they cooperate
  06-intelligence-and-decision-engine.md  How EventFlow decides (deterministic vs AI)
  07-data-metrics-and-outputs.md      What it measures, and what comes out
  08-demo-and-scenario-playbook.md    The definitive hackathon demonstration
  09-product-requirements-and-roadmap.md  Implemented / partial / planned
  10-project-and-submission-brief.md  Executive brief for judges and stakeholders
  reference/                          Engineering contracts (deep technical detail)
  deployment/                         Reserved for deployment notes
```

## Status legend

Every capability statement in this folder carries one of these labels:

| Label | Meaning |
| --- | --- |
| **IMPLEMENTED** | Runs in the repository today and is covered by a test or a verified run |
| **PARTIAL** | The mechanism exists and runs, but with a documented boundary (for example a deterministic fallback instead of a native solver, or an external service that must be configured) |
| **PLANNED** | Specified and/or partially scaffolded, but not usable end to end today |

## Where the engineering detail lives

`docs/reference/` is the **engineering contract set** — not product documentation. Read it only
when you need exact field names, units, validation rules or schemas.

| Reader | Start here |
| --- | --- |
| Judge, evaluator, stakeholder | [01-product-overview.md](01-product-overview.md) → [10-project-and-submission-brief.md](10-project-and-submission-brief.md) |
| Operator or presenter | [04-user-journeys-and-workflows.md](04-user-journeys-and-workflows.md) → [08-demo-and-scenario-playbook.md](08-demo-and-scenario-playbook.md) |
| Engineer joining the project | [05-system-architecture.md](05-system-architecture.md) → [06-intelligence-and-decision-engine.md](06-intelligence-and-decision-engine.md) → [reference/](reference/README.md) |
| Anyone running it | [README.md](../README.md) at the repository root |

## Terminology

These words mean one specific thing everywhere in EventFlow. The definitions match the
implementation in `engine/src` and the reference specifications.

| Term | Definition |
| --- | --- |
| **Event** | A real gathering with a venue, a time window and a crowd. |
| **Venue** | The physical area people move through around the event. |
| **Digital Twin** | The venue represented as a graph of nodes and edges that the engine can simulate. |
| **Node** | A place people occupy: entrance, gate, zone, corridor, transit hub, exit. Holding capacity in **people**; service rate (`throughput_capacity`) in **people/minute**. |
| **Edge** | A directed connection people travel along. Flow capacity in **people/minute**; travel time in **seconds**. |
| **Crowd Group** | An aggregated population with a current location, a destination, an average speed and a route. |
| **Occupancy** | How many people are currently at a node or on an edge (a count, not a ratio). |
| **Utilization** | Occupancy (or flow) divided by the *operational* capacity. Dimensionless; `null` when capacity is zero or unknown. |
| **Queue** | People waiting at a node because admission or service is limited. |
| **Flow** | People per minute crossing an edge, or served by a node. |
| **Congestion** | A measured load/utilisation state (`LOW` → `MEDIUM` → `HIGH` → `CRITICAL`). It describes the crowd, never the graph. |
| **Scenario** | A named set of overrides (graph, crowd, disruptions, timing) simulated in isolation. |
| **Disruption** | An operational condition that changed the network (closure, reduced capacity, blocked corridor, weather, …). |
| **Strategy** | A bounded, proposed set of parameter changes. Not applied until an operator approves it. |
| **Recommendation** | A ranked, explained option presented to the operator. |
| **Alert** | A threshold crossing or risk condition that needs attention. |
| **Optimization** | Generating candidate strategies, simulating each, and ranking the measured outcomes. |
