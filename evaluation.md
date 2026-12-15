# NutriResQ — Algorithm Usage & Evaluation

A record of **how the four algorithms are used in the system** and **how their behaviour was evaluated**, with
measured results, reproduction commands and known limitations.

This document deliberately avoids implementation walkthroughs. For code-level detail, see the algorithm files
listed in section 3.

---

## 1. Scope

NutriResQ is a decision-support system for food rescue: it decides **which food packages go into which vehicle**,
**which roads are driven between stops**, and **in what order each vehicle visits its stops**, under capacity,
eligibility and road-availability constraints.

Four DAA paradigms are implemented from scratch in plain TypeScript — no third-party optimisation library
(backend dependencies are `express`, `pg`, `zod`, `cors`, `dotenv`, `nodemailer` only):

| Paradigm | Algorithm | Question it answers |
|---|---|---|
| Greedy / best-first search | **A\* Search** | *How do we get from A to B on the road network?* |
| Dynamic Programming | **Multiple Knapsack** | *Which packages go into which vehicle?* |
| Divide & Conquer | **Closest Pair of Points** | *Which two facilities are geographically nearest?* |
| Approximation / heuristic | **Ant Colony Optimisation** | *In what order does each vehicle visit its stops?* |

Each algorithm has its textbook baseline implemented beside it, so correctness and quality are **measured**,
not asserted.

---

## 2. How the Four Algorithms Are Used Together

They are not independent features. They form **one pipeline**, where each algorithm solves a sub-problem the
other three cannot.

```
 donations + vehicles + roads
            │
            ▼
 ┌────────────────────────────────────────┐
 │ 1. VALIDATE                            │
 │    expired / ineligible / oversized /  │
 │    unreachable filtered with reasons   │
 └────────────────────────────────────────┘
            │
            ▼
 ┌────────────────────────────────────────┐
 │ 2. MULTIPLE KNAPSACK (DP)              │
 │    package → vehicle allocation        │
 └────────────────────────────────────────┘
            │  allocations decide which stops exist
            ▼
 ┌────────────────────────────────────────┐
 │ 3. A* SEARCH                           │
 │    pairwise road cost matrix           │
 └────────────────────────────────────────┘
            │  cost matrix feeds the sequencer
            ▼
 ┌────────────────────────────────────────┐
 │ 4. ANT COLONY OPTIMISATION             │
 │    visit order per vehicle             │
 └────────────────────────────────────────┘
            │
            ▼
   routes, costs, benchmarks, warnings

   ── in parallel, as analysis ──

 ┌────────────────────────────────────────┐
 │ 5. CLOSEST PAIR (D&C)                  │  nearest two facilities
 │ 6. CONNECTIVITY ANALYSIS               │  which location pairs are unreachable
 └────────────────────────────────────────┘
```

### Why no algorithm can be replaced by another

| If you remove… | What breaks |
|---|---|
| **DP** | Nothing decides *which packages* are carried; A\* and ACO only care about locations, not cargo |
| **A\*** | No road cost between locations; ACO would have to search the graph on every transition |
| **ACO** | Packages are allocated but never sequenced into a multi-stop route |
| **Closest pair** | The proximity analysis disappears; it answers a geographic question, not a routing one |

A useful one-line summary:

> **DP decides *what* goes in each van, A\* decides *how* to reach each stop, ACO decides *in what order*, and
> divide-and-conquer answers *which two facilities are closest*.**

### Ordering and precedence inside the pipeline

- **Eligibility first.** Expired, ineligible, reserved, unavailable-recipient and oversized packages are removed
  **before** allocation, so the DP never sees an invalid item.
- **Stops are derived from the allocation only.** A location is visited because a package assigned to that vehicle
  requires it — never because it exists in the dataset.
- **Pickup-before-delivery is structural.** A delivery job is evaluated as one atomic unit
  (`current → pickup → delivery`), so an invalid sequence cannot be produced in the first place.
- **Closed roads are excluded when the graph is built**, and unreachable destinations are reported explicitly
  rather than silently dropped.
- **Post-validation recomputes constraints independently** of the solvers; the run reports `failed`, `partial` or
  `complete` from that verification, not from what the algorithms claim.

---

## 3. Where Each Algorithm Is Used

| Algorithm | Role in the system | Input | Output | Complexity | Baseline |
|---|---|---|---|---|---|
| **A\* Search** | Road path between two locations; builds the pairwise cost matrix used by ACO | Weighted directed graph of available roads, start, goal, heuristic | Path, total cost, nodes expanded, unreachable reason | O(E log V) typical | Dijkstra (`dijkstra.ts`) |
| **Multiple Knapsack (DP)** | Assigns eligible packages to vehicles of different capacities | Eligible packages with weight + value, vehicle capacities | Assignments per vehicle, total value, unallocated packages with reasons | O(n · k · Π(Cⱼ+1)) | Greedy by value/weight (`greedy-knapsack.ts`) |
| **Closest Pair (D&C)** | Proximity analysis over donors, recipients and hubs | Projected 2-D coordinates | Nearest pair and distance in metres | O(n log n) | Brute force O(n²) (`brute-force-closest-pair.ts`) |
| **Ant Colony Optimisation** | Visit order of pickup/delivery jobs per vehicle | Jobs, cost matrix from A\*, ACO parameters, seed | Ordered route, total cost, per-trial best/average/worst | O(iter · ants · n²) | Nearest neighbour (`nearest-neighbor.ts`) |

**Implementation locations**

```
backend/src/algorithms/
  astar.ts                       dijkstra.ts
  multiple-knapsack-dp.ts        greedy-knapsack.ts
  closest-pair.ts                brute-force-closest-pair.ts
  aco.ts                         nearest-neighbor.ts
  lib/optimality.ts              exhaustive verification for the DP
  lib/graph.ts                   graph construction, projection, admissible heuristic
  lib/route.ts                   shared job model for ACO and nearest neighbour
```

All algorithm modules are pure: no SQL, no HTTP, no framework coupling. That is why the whole suite runs without
a database.

---

## 4. Real-World Use Cases

| Algorithm | Real-world question | Why this paradigm |
|---|---|---|
| **A\*** | *"A bakery has surplus bread for a community kitchen, but a bridge is closed — which roads do we drive, and what does it cost?"* | Point-to-point shortest path with a geographic heuristic; closed edges are simply absent from the graph |
| **Multiple Knapsack** | *"Three vans of 60, 45 and 50 kg capacity, nineteen eligible packages — which combination maximises humanitarian value without splitting or duplicating a package?"* | Choosing items under multiple capacity constraints is exactly multiple knapsack; DP gives the optimal choice at this size |
| **Closest Pair** | *"Which two facilities are geographically nearest? That pair is the candidate for a shared collection or a consolidation decision."* | Nearest-neighbour search in a plane is classically divide-and-conquer, avoiding the O(n²) comparison of every pair |
| **ACO** | *"Now that each van has its packages, in what order should it collect and deliver to minimise total distance?"* | Multi-stop ordering is a TSP variant (NP-hard); an approximation heuristic with visible variance is the honest choice at this scale |

### Changing conditions (the proposal's fourth challenge)

The simulator supports every condition named in the proposal, on a **cloned** scenario, leaving the original
untouched:

| Condition | Supported |
|---|---|
| Roads close | Road availability toggle |
| Donations expire | Donation status change |
| Vehicles become unavailable | Vehicle availability toggle |
| Vehicle capacity changes | Capacity edit |
| Food supply drops | Percentage supply shock |
| Recipient needs change | Demand / priority edit |
| Sensitivity analysis | Remove top-N urgency recipients into a variant |

Every edit is written to an audit trail, and any comparison is computed from **two stored runs**, never from live
state.

---

## 5. Evaluation Evidence

### 5.1 Unit test suite

```bash
cd backend
npm test
```

**87 tests across 8 files, no database required.**

| Test file | What it establishes |
|---|---|
| `astar.test.ts` | Shortest path and cost; unreachable goal returns `Infinity` with a reason; closed roads respected |
| `knapsack.test.ts` | DP agrees with exhaustive enumeration; greedy gap; oversized items; zero capacity |
| `closest-pair.test.ts` | D&C agrees with brute force; textbook example; duplicate coordinates |
| `aco.test.ts` | Seeded determinism; best ≤ average ≤ worst; unreachable jobs excluded from scoring |
| `optimization.test.ts` | Full pipeline; eligibility filtering; partial allocation semantics |
| `scenario.test.ts` | Simulator mutations, guards and audit records |
| `api.test.ts` | HTTP contracts and error shapes |
| `seed-data.test.ts` | Dataset integrity (counts, references, cost units) |

### 5.2 Cross-checks against baselines

Every algorithm is compared with an independent implementation on the **same data**, and the comparison is stored
with the run rather than recomputed:

| Paradigm algorithm | Baseline | Result |
|---|---|---|
| A\* Search | Dijkstra, same graph, same pairs | Identical path cost; fewer nodes expanded |
| Multiple Knapsack (DP) | Greedy by value/weight | **41,250 vs 38,530** objective (DP better) |
| Closest Pair (D&C) | Brute force O(n²) | Both **481.198 m**, agreement to 6 decimals |
| Ant Colony Optimisation | Nearest neighbour | **65.5 km vs 66.8 km** total road cost |

### 5.3 Optimality verification for the DP

The DP's correctness is checked against **independent exhaustive enumeration** on the largest prefix of the
instance that fits an enumeration budget:

| Measurement | Value |
|---|---|
| Items verified | 8 of 19 packages |
| Assignments enumerated | 65,536 (`(vehicles+1)^items` = 4⁸) |
| Matching objective value | 32,950 |
| Verdict | `matched: true` |

**Stated limitation:** this is evidence on a **prefix**, not a proof for the full instance. The DP is exact by
construction; the enumeration exists to catch implementation errors. The UI and API both state this.

### 5.4 Scale / complexity benchmark

```bash
npm run bench:scale
```

Prints CSV to stdout (`algorithm, instance, size, metric, value, unit, note`); nothing is written to disk.

| Measured | Sizes | Evidence produced |
|---|---|---|
| A\* vs Dijkstra | 10×10 → 40×40 grid road networks | Node-expansion counts and cost-agreement flag |
| Closest pair D&C vs brute force | 100 → 4,000 points | Divergence between O(n log n) and O(n²) |
| DP runtime | 10 → 30 packages | Growth against state-space size |
| ACO runtime | 4 → 10 jobs | Heuristic scaling |

The `note` column states what each measurement does and does **not** prove — the benchmark is written not to
overclaim.

### 5.5 End-to-end run (deployed system, measured)

One full optimisation run on the seeded scenario:

| Metric | Value |
|---|---|
| Status | `partial` (fleet cannot carry everything in one pass) |
| Eligible packages | 19 of 24 donations |
| Vehicles used | 3 of 5 available (60, 45, 50 kg) |
| Allocated weight | **154 / 155 kg** |
| Capacity utilisation | **99.35 %** |
| Total road cost | **65.50 km** |
| Routes | 3 required, 0 partial routes |
| Unallocated packages | 15, each with a reason (expired / ineligible / oversized / capacity-limited) |
| Reachable location pairs | 702 of 756 (54 unreachable) |
| DP objective | **41,250** (greedy baseline 38,530) |
| DP state space | **143,106** states |
| ACO trials | 20 trials, 40 complete tours per vehicle |
| ACO spread | best **65.5** / average **68.575** / worst **79.4** km |
| Server runtime | ~1.19 s |

---

## 6. How to Reproduce

```bash
# 1. Backend checks (no database needed)
cd backend
npx tsc --noEmit          # type check
npm test                  # 87 tests, 8 files

# 2. Complexity benchmark
npm run bench:scale

# 3. Full system
npm run db:migrate
npm run db:seed
npm run dev               # API on :4000

# 4. Frontend (second terminal)
cd ../frontend
npm install
npm run dev               # app on :5173
```

**Algorithmic evaluation endpoints** (admin session required):

| Endpoint | Purpose |
|---|---|
| `POST /api/algorithms/astar` | A\* with the Dijkstra baseline and node-expansion counts |
| `POST /api/algorithms/knapsack` | DP with the greedy baseline and optional optimality check |
| `POST /api/algorithms/closest-pair` | D&C with the brute-force baseline |
| `POST /api/algorithms/aco` | ACO with the nearest-neighbour baseline and per-trial statistics |
| `POST /api/optimize` | The full pipeline; returns routes, allocations and stored benchmarks |
| `GET /api/runs/:id` | Replays a stored run from `result_json` — never recomputed |

The same results are visible in the application under **Algorithms** (per-algorithm lab) and **Benchmarks**
(all baselines recorded per run).

---

## 7. Summary of Measured Results

| Quantity | Value |
|---|---|
| Dataset | 28 locations · 62 roads (1 closed) · 15 donors · 10 recipients · 24 donations · 5 vehicles (3 available) |
| Tests | 87 passing across 8 files |
| DP vs greedy | 41,250 vs 38,530 |
| DP state space | 143,106 |
| DP optimality check | 65,536 assignments, match at 32,950 on an 8-item prefix |
| Closest pair | 481.198 m; D&C and brute force identical |
| ACO best / average / worst | 65.5 / 68.575 / 79.4 km over 20 trials |
| ACO vs nearest neighbour | 65.5 km vs 66.8 km |
| Full run | `partial`, 154/155 kg, 99.35 % utilisation, 65.50 km |

---

## 8. Known Limitations (stated deliberately)

| Limitation | Detail |
|---|---|
| **A\* open list** | Implemented as a sorted array, not a binary heap. Irrelevant at V = 28, but the textbook structure is a heap |
| **DP optimality evidence** | Verified on a prefix (8 of 19 items), not the full instance |
| **ACO has no optimality guarantee** | It is a heuristic; best/average/worst are reported so variance is visible |
| **Closest pair is straight-line** | Projected Euclidean distance, not road distance. It is analysis output and is not used for routing |
| **Heuristic admissibility** | Straight-line km is admissible only while road cost ≥ great-circle distance; for any other cost unit the heuristic degrades to zero |
| **State-space guard** | If Π(Cⱼ+1) exceeds `maxStates`, the DP refuses with an error instead of returning an approximation |
| **Frontend testing** | Verified by TypeScript, ESLint, production build and manual QA rather than a frontend test runner |
| **Cold start (deployment)** | The free-tier backend sleeps when idle; the first request after ~15 minutes can take 30–50 s |

---

## 9. Anticipated Evaluation Questions

| Question | Answer |
|---|---|
| Why DP instead of greedy for allocation? | Greedy is O(n log n) but not optimal — 38,530 vs the DP's exact 41,250 on the same instance |
| Why not use DP for routing? | Exact TSP-style DP is O(2ⁿ·n²); with 19 jobs it is infeasible — that is precisely why ACO exists here |
| Is A\* guaranteed optimal? | Yes, with an admissible heuristic; verified against Dijkstra on identical pairs, and it expands fewer nodes |
| How is the DP's correctness demonstrated? | Independent exhaustive enumeration on the largest prefix within budget (65,536 assignments), plus unit tests |
| What happens when total capacity is insufficient? | Best feasible **partial** allocation; status `partial`; every unallocated package listed with a reason |
| How are closed roads handled? | Excluded when the graph is built; unreachable pairs reported by name, never silently dropped |
| Does ACO guarantee the shortest order? | No — it is an approximation. Best, average and worst are stored per vehicle and compared with nearest neighbour |
| How is ACO made reproducible? | A seeded random number generator; the same seed produces identical tours, covered by tests |
| Is pickup-before-delivery enforced? | Structurally: each job contributes pickup→delivery legs atomically, so an invalid sequence cannot be generated |
| What is the objective function? | Σ (value_score × recipient_priority) subject to per-vehicle capacity and one vehicle per package |
| Why is closest pair not part of routing? | It answers a proximity question, not a path question; using straight-line distance as road cost would be incorrect |
| What are the failure modes? | Disconnected graph → explicit unreachable result; oversized package → reported unallocated; state limit → refuses; unreachable job → excluded from ACO scoring |

---

## 10. One-Line Summary

> Four paradigms, four baselines, one pipeline — dynamic programming chooses what each van carries, A\* computes
> how to reach each stop, ant colony optimisation orders the visits, and divide-and-conquer identifies the nearest
> pair of facilities — with every claim backed by a baseline running on the same data.
