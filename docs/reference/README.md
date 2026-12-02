# Engineering Reference

**This is not product documentation.** Everything here is an engineering contract: exact field
names, units, validation rules, state transitions and schemas. Read it when you are changing the
system, not when you are trying to understand the product.

Start with [../01-product-overview.md](../01-product-overview.md) and
[../05-system-architecture.md](../05-system-architecture.md) if you are new to EventFlow.

## Phase labels (P1 … P5)

The reference documents use the project's internal phase numbering. The mapping is:

| Label | Meaning in this repository |
| --- | --- |
| **P1** | Deterministic core — `engine/src/` |
| **P2** | Decision intelligence — `strategy/src/` |
| **P3** | Platform / API / persistence — `backend/` |
| **P4** | Operator interface — `frontend-ideal/` and the root command center (`src/`) |
| **P5** | Operational delivery and coordination |

Those labels appear in the reference set and in some code comments. They are historical names for
components, not separate products.

## What is here

### `engine/` — digital twin, crowd, disruption, prediction, optimization, simulation
| Document | Defines |
| --- | --- |
| [EV-006Graph_model.md](engine/EV-006Graph_model.md) | Nodes, directed edges, capacity, traversal, operational state, status provenance |
| [EV-007_Crowd_Model.md](engine/EV-007_Crowd_Model.md) | Crowd groups, movement, accumulation, utilization, density, overload, queues, metric contract |
| [EV-008_Disruption_model.md](engine/EV-008_Disruption_model.md) | Disruption types, severity, lifecycle, declared operational effects, conflict rules |
| [EV-009_Prediction.md](engine/EV-009_Prediction.md) | Forecast targets, horizon, confidence semantics, staleness, failure paths |
| [EV-010_Optimization.md](engine/EV-010_Optimization.md) | Decision variables, constraints, objective, solver interface, ranking, approval handoff |
| [EV-011_Simulation.md](engine/EV-011_Simulation.md) | Sandbox scenarios, isolation, execution loop, metrics, timelines, determinism |
| [P1_CROWD_DISRUPTION_STATUS.md](engine/P1_CROWD_DISRUPTION_STATUS.md) | Fix-phase engineering status: what is implemented and what remains |
| [P1_CROWD_SIMULATOR.md](engine/P1_CROWD_SIMULATOR.md) | How to run the deterministic engine harness (`npm run test:crowd`) |

### `backend/` — API, data model, security, errors, configuration
| Document | Defines |
| --- | --- |
| [EV-005_Data_Model.md](backend/EV-005_Data_Model.md) | Stored entities, fields, relationships, storage authority |
| [EV-016_API.md](backend/EV-016_API.md) | Endpoint groups and request/response contracts |
| [EV-020_External_Data.md](backend/EV-020_External_Data.md) | External data ownership, weather/transport inputs, invalid-data handling |
| [EV-022_Execution_Model.md](backend/EV-022_Execution_Model.md) | Approval → execution, records, duplicate protection, auditability |
| [EV-023_Security.md](backend/EV-023_Security.md) | Roles, authentication, authorization boundaries |
| [EV-024_Error_Handling.md](backend/EV-024_Error_Handling.md) | Error categories, envelopes, failure behaviour, transactions |
| [EV-029_Configuration.md](backend/EV-029_Configuration.md) | Configuration categories, secrets, environment separation |
| [EV-037_API_Examples.md](backend/EV-037_API_Examples.md) | Worked request/response examples |

### `strategy/` — strategy model, policy, workflow, AI
| Document | Defines |
| --- | --- |
| [EV-012 — Strategy Model.md](strategy/EV-012%20—%20Strategy%20Model.md) | Strategy structure, actions, parameters, validation, lifecycle |
| [EV-013 — Priority Policy.md](strategy/EV-013%20—%20Priority%20Policy.md) | Competing objectives, hard constraints vs soft objectives, weighting |
| [EV-014 — Decision Workflow.md](strategy/EV-014%20—%20Decision%20Workflow.md) | Detection through approval, execution and monitoring |
| [EV-015_State_Machine.md](strategy/EV-015_State_Machine.md) | Valid states and transitions |
| [EV-021 — AI Specification.md](strategy/EV-021%20—%20AI%20Specification.md) | AI responsibilities, inputs, outputs and hard boundaries |
| [EV-032 — Strategy Catalog.md](strategy/EV-032%20—%20Strategy%20Catalog.md) | Concrete mitigation strategies and their parameters |
| [EV-042 -  ML Research Specification.md](strategy/EV-042%20-%20%20ML%20Research%20Specification.md) | Why custom ML is deferred, and the decision gate for adding it |

### `architecture/`
| Document | Defines |
| --- | --- |
| [EV-003_Architecture.md](architecture/EV-003_Architecture.md) | Component ownership and responsibility boundaries |

### `migration/`
Historical record of the frontend migration that produced `frontend-ideal/` (the source folders it
describes have been removed from the repository). Kept so that "why is it built this way" has an
answer without re-reading the code.

### Root of this folder
| Document | Defines |
| --- | --- |
| [Weather_Digital_Twin.md](Weather_Digital_Twin.md) | The weather enhancement: provider, severity mapping, digital-twin flow, map, AI narrative, provenance labels |

## Other engineering documents outside this folder

| Document | Purpose |
| --- | --- |
| [`backend/IMPLEMENTATION_NOTES.md`](../../backend/IMPLEMENTATION_NOTES.md) | Implementation decisions and known gaps in the backend |
| [`backend/P1_BACKEND_INTEGRATION_REQUIREMENTS.md`](../../backend/P1_BACKEND_INTEGRATION_REQUIREMENTS.md) | The engine → backend integration requirements and their status |
| [`integration/transport/README.md`](../../integration/transport/README.md) | Engine → API transport: payload mapping, configuration, retry/queue behaviour |
| [`engine/src/README.md`](../../engine/src/README.md) | The engine's public API surface in one page |
