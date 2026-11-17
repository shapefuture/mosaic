# Experiment program: the 30 tests, wired into chimera, MOSAIC and the engine

Companion to `ENGINE_CODESIGN.md`. Source: your 30-test plan (groups A–E). This
document maps each test to the component it decides, fixes kill criteria that
would give wrong answers, adds the tests the plan is missing, and turns the whole
plan into something the system runs and judges itself.

## 1. The main change: the test plan becomes system data

Each test is a hypothesis with a cost, an expected value and a machine-checkable
kill predicate. chimera already has the right structure (`hypothesis_queue.py`:
`expected_value`, `confidence`, `cost`, `risk`, WAL-backed). MOSAIC already has the
right judge (`control/law.py` ranks actions by marginal value per cost; the
promotion gate decides adoption).

So:

1. Each test is a `Hypothesis` row whose kill and confirm criteria are predicates
   over the measured ledger, not prose.
2. The runner records every benchmark and real session into chimera's WAL in full
   (prompt, output, tool calls, timings, engine telemetry). Group B needs this, and
   so does every later test.
3. A test result resolves its hypothesis; MOSAIC's gate promotes the matching
   feature only when the predicate holds on recorded data.

This replaces the self-validating gauntlet pattern (constants such as
`gpu_work_fraction = 0.0` passing their own gate) with measured verdicts.

## 2. Two kill criteria to fix before running anything

### 2.1 The benchmark is too small to detect the effects the plan looks for

Computed: minimum detectable difference in solve rate (two-sided 5%, 80% power,
independent arms, worst case p ≈ 0.5):

| Tasks per arm | Detectable gap |
|---|---|
| 12 | ≈ 57 points |
| 36 | ≈ 33 points |
| 100 | ≈ 20 points |
| 300 | ≈ 11 points |

Tests 2, 3, 10, 16 and 29 kill on gaps of 10 points or "solve rate drops". With 12
or 36 tasks that verdict is mostly noise in both directions. Fixes:

- **Loop tests (A):** run each task several times per arm, analyse paired by task,
  and stop early with a sequential test (see far transfer below) instead of a
  fixed sample.
- **Engine approximations (16, 17, 19, masked experts in 15):** judge on
  teacher-forced recorded transcripts, which give thousands of tokens instead of
  dozens of tasks: top-1 agreement and KL divergence against the unmodified model,
  per token. Use solve rate only as a final confirmation.

### 2.2 Test 25's threshold is far too lenient

At 160 tokens/s the whole per-token budget is 6.25 ms (computed). An expert fetch
of 5 ms nearly doubles a token's time. Allowed cold-expert misses per token for a
10% slowdown (computed):

| Fetch time per expert | Misses per token allowed |
|---|---|
| 0.5 ms | 1.25 |
| 1 ms | 0.62 |
| 5 ms | 0.12 |

Replace the kill with: **measured fetch time × measured miss rate per token
(from test 15's usage log) > 10% of the token budget.** Test 25 and test 15
together decide SSD paging; neither alone can.

## 3. Tests the plan is missing

| # | Test | Measure | Kill if | Why it matters |
|---|---|---|---|---|
| 31 | Expert union for multi-token passes | From test 15's router log: distinct experts per layer over windows of k = 2, 4, 8 consecutive tokens | Growth close to independent routing (≈ 3.6× at k = 4 for 128/8) | Decides whether tests 11, 28 and draft verification pay off on an MoE model at all (see `ENGINE_CODESIGN.md` §3). Free: same hooks as 15 |
| 32 | Pass time vs tokens per pass | Time one forward pass for 1–16 tokens on the real model | Time grows linearly from k = 2 | The other half of the draft-verification payoff |
| 33 | Real-work predictability | Replay a week of real requests: was each predictable from repo state just before? | Under 20% predictable | Test 8 measures pre-solving on a benchmark; only real logs say whether your work is predictable |
| 34 | Pre-solve leakage control | Repeat test 8 with the task's own tests hidden | Gain disappears | If the visible tests reveal the task, test 8 is trivially positive |
| 35 | Stale pre-solution rate | Share of pre-solutions invalidated by later commits before use | Over 50% invalidated | Sets how aggressively the idle pre-solver should work |

## 4. Mapping: which test decides which component

| Component | Tests | Owner |
|---|---|---|
| Checking-driven loop (tests after write, script per step, parallel attempts) | 1, 2, 6 | chimera runner, `candidate_portfolio.py`, `test_impact_selector.py` |
| Thinking budget escalation, model tiers | 3, 10 | chimera `route_advisor.py`; MOSAIC `MarginalValueController` |
| Property-first bug hunts | 4 | MOSAIC verification cascade + counterexample store + delta-debugging |
| Operations instead of text | 5, 14 | Engine-independent tool layer; MOSAIC IR |
| Context never read twice | 7, 13, 19 | chimera context modules; engine prefix-state cache |
| Idle pre-solver | 8, 33, 34, 35 | chimera `hypothesis_queue.py` + branch workspace; `plan_cache.py` keying |
| Reflexes, compiled procedures, overnight adapter | 9, 29 | MOSAIC procedure mining, experience memory, hotness compiler |
| Draft verification and forced tokens | 11, 12, 28, 31, 32 | Engine `step(drafts, constraint)` |
| Expert pinning, deletion, SSD paging | 15, 25, 31 | Engine Phase 2 |
| Approximate skipping (columns, early exit) | 16, 17, 21 | Engine Phase 3, behind checks only |
| Exact vocabulary pruning | 18 | Engine `constraint` path |
| Kernels and weight formats | 20, 22 | Engine weight-format layer (`lut.metal`) |
| Placement on CPU, GPU, Neural Engine; power | 23, 24, 26 | Engine scheduler |
| Custom model mechanisms | 27, 30 | Phase 4, research only |

## 5. Far transfer: fields that solved the same structure

- **Branch prediction in CPUs → the idle pre-solver.** A CPU speculates only when
  expected gain exceeds misprediction cost, tracks accuracy per branch, and
  throttles bad predictors. Apply directly: per task category, track pre-solve hit
  rate (test 33) and invalidation rate (test 35), and only pre-solve categories
  whose hit rate × time saved exceeds compute and heat cost. Same logic chimera's
  `speculative_tools.py` already uses for one-step tool speculation.
- **Adaptive clinical trials → the small-benchmark problem.** Sequential
  probability ratio tests stop an arm as soon as evidence is decisive, so most
  arms finish in far fewer runs than a fixed design, and futile arms are dropped
  early. Use this for every group A test; it also gives MOSAIC's gate a principled
  stopping rule.
- **Profile-guided optimisation in compilers → expert deletion and hotness.**
  Compilers specialise code to measured hot paths and keep a slow generic path for
  the rest. That is test 15 plus the SSD fallback: specialise the resident model
  to your workload's experts, never lose correctness on a miss.
- **CDN and cache hierarchies → context reuse and state caching.** Content-addressed
  objects, hit-rate accounting per tier (GPU memory, RAM, SSD), and eviction by
  measured reuse distance. Test 13 is the hit-rate measurement; the engine's
  prefix-state cache is the cache.
- **Query planners in databases → choosing tests and tiers.** A planner picks the
  cheapest plan from cost estimates refined by observed statistics. MOSAIC's
  `MarginalValueController` should rank both features and experiments the same
  way, with costs taken from the ledger rather than set by hand.

## 6. Order

1. **Day 1:** make the runner save full transcripts into the WAL (prerequisite for
   B and C). Run 1–4 with repeats and sequential stopping. Run 11–13 and 33 on
   saved transcripts and logs.
2. **Next:** 15 together with 31 (same router hooks), 32, and 23. These settle the
   expert, draft-verification and processor questions that Phases 1–2 of the
   engine depend on.
3. **Then:** 25 with the corrected kill, 5, 8 with 34 and 35, 9, 10.
4. **Engine approximations (16–19):** teacher-forced metrics first.
5. **Group E** only after the ledger shows the engine, not the loop, dominates time.

## 7. Claims

- Computed in this session: power table, per-token budget and miss budget,
  expert-union figures (in `ENGINE_CODESIGN.md`).
- From your plan, not rechecked: 160 tokens/s, 972 MHz clock, benchmark sizes,
  model names, whether Kapitsa's files load in MLX.
- The far-transfer mappings are design reasoning, not measured results.
