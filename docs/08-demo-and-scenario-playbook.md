# 08 — Demo & Scenario Playbook

**The definitive guide to demonstrating EventFlow.** Written to be used live, at the competition,
by someone who has read it once.

## 0. Demo objective

In ten minutes, prove three things:

1. **The problem is real** — crowds accumulate at hard capacity limits, and operators must decide
   before they can be sure.
2. **The system is real** — a deterministic engine measures the crowd, a sandbox tests options
   without touching the event, and a human approves what happens.
3. **The numbers are real** — nothing on screen is a hardcoded mock, and the product says so itself
   when a source is unavailable.

**The one sentence to land:** *"EventFlow lets an operator rehearse the incident before it happens,
and shows them the measured result instead of an opinion."*

---

## 1. Pre-flight checklist (do this 15 minutes before)

| # | Check | Command / action | Pass criterion |
| --- | --- | --- | --- |
| 1 | Node 22.13+ installed | `node -v` | v22.13 or newer |
| 2 | Dependencies installed | `npm install` (root) | completes without error |
| 3 | Backend environment ready | `backend/.env` exists with a reachable `DATABASE_URL`; `backend/.venv` has `requirements.txt` installed | `bash backend/run_backend.sh` passes its `SELECT 1` pre-flight |
| 4 | Whole app launches and self-verifies | `npm run test` | prints the URL, login and "all checks passed"; the console stays running |
| 5 | Engine suites green | `npm run test:unit` | `109 passed` |
| 6 | Backend suites green | `cd backend && ./.venv/Scripts/python.exe -m pytest -q` | `172 passed` |
| 7 | Map key present (only for map features) | `GOOGLE_MAPS_API_KEY` set in the root `.env`, then `npm run env:sync` | the map renders; if absent, the app shows an actionable error, not a fake map |
| 8 | Weather reachable | any network access | the weather card shows **LIVE**; offline shows **DEMO FALLBACK** with the reason |
| 9 | Orchestrator connected (only for Track B) | `ORCHESTRATOR_URL` (+ `ORCHESTRATOR_TOKEN`) in the root `.env` | AI Sandbox shows the connected state instead of a disconnected notice |
| 10 | Browser tabs prepared | Tab 1: dashboard (`http://localhost:5173`). Tab 2: API docs (`http://localhost:8000/docs`). Tab 3: console (`http://127.0.0.1:3000`) | all three load |

**If something is not ready, do not hide it — narrate it.** "This service is not connected, so the
product shows the real state instead of inventing a number" is a stronger answer than a staged one.

### Choosing your track

| Track | Requires | Use when |
| --- | --- | --- |
| **A — Engine + weather what-if** | Node only (+ backend for login/health) | Safest, most impressive technically, guaranteed offline |
| **B — Full operator story** | Orchestrator service configured | The environment is fully connected |
| **C — Technical credibility** | Node + Python | Judges ask "is this real, or a UI?" |

A full ten-minute demo can run **A → B → C** with a 5-6 minute Track A, 3-4 minute Track B, and a
1-2 minute Track C.

---

## 2. The narrative arc

Every track tells the same story. Learn this arrow chain; it is the whole product.

```mermaid
flowchart LR
  BEFORE[BEFORE<br/>headroom left] --> D[DISRUPTION<br/>something changes]
  D --> IMP[IMPACT<br/>measured, not guessed]
  IMP --> ANA[ANALYSIS<br/>where and why]
  ANA --> OPT[OPTIMIZATION<br/>options simulated]
  OPT --> RES[RESPONSE<br/>approved, actionable]
  RES --> OUT[IMPROVED OUTCOME<br/>measured delta]
```

| Beat | What the audience must understand |
| --- | --- |
| **BEFORE** | The venue has hard limits, expressed in people and people per minute |
| **DISRUPTION** | A real operational change occurs (a gate fails, rain arrives, a corridor blocks) |
| **IMPACT** | The same engine simulates the normal and disrupted worlds — the difference is *measured* |
| **ANALYSIS** | The system names the entity and the mechanism responsible |
| **OPTIMIZATION** | Options are simulated and ranked by measured outcome, not by how good they sound |
| **RESPONSE** | A human approves; approval is recorded and becomes role-specific instructions |
| **IMPROVED OUTCOME** | The comparison shows the improvement — and the live state was never touched |

---

## 3. Track A — Digital twin + weather what-if (5–6 min, guaranteed)

**Setup:** dashboard tab open at the Overview page, backend running.

| Step | Do | Say |
| --- | --- | --- |
| 1 | Scroll to the **live weather** card | "This is live weather at the venue — it's badged LIVE, and if the network drops it says DEMO FALLBACK *with the reason*. We never pass a mock off as live." |
| 2 | Point at the **venue map** | "The venue is a graph: five places, the connections between them, each with a holding capacity in people and a flow capacity in people per minute. That's the digital twin." |
| 3 | Read the **headline numbers** with rainfall low (~5 mm/h), then run the twin | "Baseline: this is the venue behaving normally, computed by the engine — nothing here is typed in." |
| 4 | Drag **rainfall** to ~100 mm/h and run again | "Now the disruption: heavy rain. It slows travel and cuts capacity on the exposed links — the same parameters the engine already understands." |
| 5 | Point at the comparison deltas | "Congestion, queue, arrived population, capacity violations — baseline on the left, weather on the right. Both numbers came from the *same* engine, so the difference is a measurement, not a claim." |
| 6 | Point at the map overlay | "These dashed edges are the ones the weather actually affects, and these are the nodes that became congested." |
| 7 | Read the **AI impact analysis** | "The AI explains the delta by quoting the engine's numbers. It is not allowed to compute or invent a number — and you can see its confidence is labelled as a model estimate with its basis." |
| 8 | Return rainfall to ~5 mm/h and run again | "Back to baseline, exactly. Rehearsing a catastrophe didn't change the live event — scenarios run on copies. That isolation is enforced and tested." |

**The killer line for step 8:** *"We just simulated a disaster on the venue. The live event didn't
notice."*

---

## 4. Track B — The full operator story (3–4 min, needs the orchestrator)

**Setup:** console tab open, signed in. If the orchestrator is connected, the AI Sandbox pages are
live; otherwise run the offline variant in §4b.

**Story:** a gate is failing at the north entrance during a festival.

| Step | Do | Say |
| --- | --- | --- |
| 1 | **Live Map** | "This is the operator's view. The map is locked to the saved event area — everyone is looking at exactly the same real geography." |
| 2 | Point at nodes/routes | "Nodes are places with real capacities; routes are real roads and walkways. Route geometry and congestion are computed server-side — the interface never invents a route." |
| 3 | **AI Sandbox → record an incident**: "North gate capacity failing; arrivals backing up" | "An incident becomes a structured situation, not a chat message." |
| 4 | Click **Generate AI response strategies** | "The AI proposes strategies *from an approved catalog* — it doesn't freelance. Each one arrives with a **Simulate strategy** button, because nothing is trusted until the engine has run it." |
| 5 | Simulate the recommended strategy | "Here's the simulated outcome: predicted crowd reduction, residual risk, and the constraints that were checked. Note it says **human approval required**." |
| 6 | Approve | "Approval is recorded with who approved it. The system cannot execute anything on its own — there's no hidden execute path, and approval is a coordinator-only action." |
| 7 | **Updates** | "The approved response becomes instructions for exactly the groups who have to act: transportation, hospitality and providers, and travelers — with delivery status for each." |
| 8 | **Reports** | "And the whole decision — incident, strategies, simulation, approval, delivery — is one audit timeline, exportable. After an incident, 'we thought it would help' isn't an answer; this is." |

### 4b. Offline variant (orchestrator not connected)

Run the same arc with the command center dashboard, which needs no external AI service:

| Step | Do | Say |
| --- | --- | --- |
| 1 | **Overview** → point at the live crowd map and stats | "Headline state: crowd, capacity assumptions, alert threshold." |
| 2 | **Crowd Monitor** | "Per-zone utilization with congestion bands, and how people are moving between areas." |
| 3 | **Predictions** | "The short-horizon forecast, the current recommendation, and a route straight into testing it." |
| 4 | **Strategies** | "Two candidate interventions with their risk levels — both testable, neither trusted yet." |
| 5 | Open the **sandbox** from a strategy, choose a strategy | "Redistribution versus added capacity, side by side, with the effect on each zone." |
| 6 | **Review → approve** | "Expected improvements, warnings, and an explicit approval decision. Approve, and the execution status and activity log record it." |

---

## 5. Track C — Prove it's real, not a mock (1–2 min)

| Step | Do | Say |
| --- | --- | --- |
| 1 | Terminal: `npm run test:unit` | "109 tests: the engine, the digital-twin isolation, the weather mapping, and the dashboard. The isolation test asserts the inputs are byte-identical after a what-if run." |
| 2 | Terminal: `cd backend && ./.venv/Scripts/python.exe -m pytest -q` | "172 backend tests: contracts, auth, the workflow state machine, error envelopes, ingestion." |
| 3 | Terminal: `npm run test:crowd` | "This is the engine's own harness: deterministic presets for heavy crowds, blocked corridors, gate failures, rerouting and capacity stress — with a JSON export of the run." |
| 4 | API tab: `http://localhost:8000/docs` | "The API is a real contract: validated inputs, one consistent response envelope, role-scoped approvals, and internal ingestion endpoints for engine results." |
| 5 | Optional, if time: `npm run push:p3 -- --scenario normal --strategy-set-id 1` | "The engine's results are pushed to the backend in the engine's own serialization — there is no second wire format." |

**Say this line somewhere in Track C:** *"The UI could be rebuilt in a weekend. What takes work is a
deterministic engine whose results can be defended after an incident — that's what's here."*

---

## 6. Suggested talking points (pick per audience)

**For judges / evaluators**
- One engine drives every number in the product. The UI, the sandbox, the backend results and the
  ranking all read the same calculation.
- Determinism is a product feature: same inputs, same result, so a decision can be reconstructed.
- The human-approval gate is enforced by the system, not by convention.
- The product tells you when it doesn't know something.

**For operators / operations people**
- You get a rehearsal space: try the closure, see the queue, before you commit.
- Alerts carry the measured value and the threshold, so you can verify them.
- Rejection reasons are shown — you know *why* an option was ruled out.
- Everything you approved is on one timeline.

**For technically-minded judges**
- Digital twin validated on construction; invalid graphs are rejected up front.
- Scenario isolation is structural (copies), not a promise.
- Candidate generation is a solver boundary: the ranking pipeline does not change if a native
  constraint solver is added.
- Disruption severity is metadata; only declared, applied effects change behaviour. That single rule
  prevents the most common category of nonsense.
- Honest degradation: mock adapters identify themselves; missing keys produce labelled fallbacks.

**If asked about AI**
- "The AI is bounded on purpose: it selects from a fixed strategy catalog, explains numbers the
  engine produced, and is forbidden from calculating or inventing them. Every AI proposal is
  re-simulated by the deterministic core before it can be approved. And when no model provider is
  configured, the product still works and labels the deterministic path."

**If asked about scale**
- "Aggregate crowd groups, deterministic timesteps and isolated scenario copies are what make this
  fast enough to run repeatedly during an event. The same engine is already invoked from two
  surfaces."

---

## 7. Failure drill (rehearse this once)

| Symptom | What it means | What to do, on stage |
| --- | --- | --- |
| Weather card shows **DEMO FALLBACK** | No network to the live weather source | Point at the badge and the reason text: "This is exactly the honest-degradation behaviour — labelled fallback, never a fake live number." Continue; the engine numbers are unaffected. |
| Backend shows disconnected | `backend/.env` / database not reachable | Narrate it, then continue with Track A (the digital twin needs no backend for its math) and Track C's engine suites. |
| Console page shows "Set up your event" or a disconnected notice | No orchestrator configured | Switch to the offline variant §4b. |
| Map shows an actionable key error | No Google Maps key | Say: "No key configured, so it tells us instead of showing a fake map." Skip map-specific steps. |
| A simulation returns no feasible candidates | Every candidate was rejected (locked entities, bounds, or connectivity) | This is a real outcome — show the rejection reasons. "The system refuses to propose something it cannot justify." |
| Something is slower than expected | First run compiles/warms | Keep talking through the narrative while it finishes; do not restart anything mid-demo. |

**Never** improvise a number, and never describe a capability as working if the screen says it is not
connected. The product's credibility *is* its honesty.

---

## 8. What not to claim

| Don't say | Say this instead |
| --- | --- |
| "The AI predicts the crowd." | "Prediction values are produced outside the engine, ingested and served; the engine computes the crowd, capacity and congestion." |
| "We use an OR-Tools CP-SAT solver." | "Candidates are generated deterministically and evaluated by simulation; a native solver is a planned upgrade behind the same interface." |
| "It's production-ready authentication." | "Local development authentication for the console, plus token auth with roles on the backend API." |
| "It manages the real event automatically." | "It recommends; a human approves. There is no autonomous path." |
| "Those are live crowd numbers." | "Live where the badge says live; the what-if numbers are engine simulations and are labelled as what-if." |

---

## 9. Ninety-second version (for a noisy room or a short slot)

1. Open the dashboard. "This venue is a graph with hard capacity limits. One engine simulates the
   crowd through it."
2. Show the baseline comparison at low rainfall. "Crowd is moving; here's the measured state."
3. Drag rainfall up, run again. "Rain. Same engine. These are the measured deltas: congestion,
   queue, arrivals, violations."
4. Point at the affected edges and the analysis. "It names the mechanism, and the AI explanation
   quotes the engine rather than inventing numbers."
5. Reset and re-run. "Back to baseline — the live event never changed. Now watch the operator side:
   record an incident, strategies are proposed and simulated, and a human approves before anything
   happens. That's the product: rehearse, measure, decide, record."

---

## 10. Post-demo follow-up

If they want depth, hand them, in this order:

1. [01 — Product Overview](01-product-overview.md) — what the product is.
2. [06 — Intelligence & Decision Engine](06-intelligence-and-decision-engine.md) — how it decides.
3. [05 — System Architecture](05-system-architecture.md) — how the parts cooperate.
4. `docs/reference/` — the engineering contracts, including the exact validation rules and units.
