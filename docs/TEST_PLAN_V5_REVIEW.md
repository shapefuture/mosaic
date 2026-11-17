# Review of test plan V5 (M1 Max, Qwen3.6-35B-A3B 4-bit on Kapitsa, bench2)

Companion to `ENGINE_CODESIGN.md` and `EXPERIMENT_PROGRAM.md`. V5 is a strong
plan: one change per arm, interleaving, fixed kill criteria, and a pivot for each
failure. This review checks its numbers against the machine and the benchmark,
and lists the changes that would otherwise produce wrong verdicts.

Tags: **computed** = arithmetic done in this session; **yours** = from V5, not
rechecked; **assumed** = from memory or inferred, with a check named.

## 1. Findings that change the plan

### 1.1 The baseline cannot yet separate the modes (computed)

| Mode | Solved | 95% interval (42 runs) | Half-width if only the 14 tasks are independent |
|---|---|---|---|
| Thinking off | 15/42 (36%) | 23–51% | ±25 points |
| Two-word | 14/42 (33%) | 21–48% | ±25 points |
| Full | 9/42 (21%) | 12–36% | ±22 points |

The three runs per task are not independent: a task the model cannot do fails all
three times. The effective sample is closer to 14 than 42. A 10-point pass or kill
(A2, A3) is well inside the noise. Changes:

- **Primary metric:** hidden tests passed (150 tests) per task, not fully solved
  per run. It is continuous and more sensitive. Keep fully solved as secondary.
- **Analysis:** paired by task (each arm against the baseline on the same task),
  with a task-level bootstrap interval. The sign test in the rules is right; apply
  it per task, not per run.
- **Repetitions:** the first repetition is greedy and the others sampled, so they
  come from different distributions. Make all repetitions sampled at 0.6 and run
  greedy as a separate arm.
- **Bug hunts:** "3 of 12" can be one task solved three times. Require at least two
  distinct bug-hunt tasks solved.
- **Benchmark size:** with 14 tasks only large effects (about 25 points or more)
  are detectable by solve rate. Growing bench2 to 40 or more tasks is worth more than
  most single tests in this plan.

### 1.2 The engine is already near the memory-speed ceiling (computed + assumed)

M1 Max memory bandwidth is 400 GB/s (assumed, Apple's published figure). About 3B
active weights at 4–5 bits per weight (scales included) is 1.5–1.9 GB read per
token, giving a ceiling of 213–267 tokens/s. Measured 160–190 tokens/s is 60–89% of
that ceiling.

Consequences:
- Faster kernels at the same bits per weight can give at most about 1.1–1.6×.
- Real engine gains need fewer bytes per token (C2 column skipping, C6 fewer
  experts per token) or more tokens per byte (drafts, parallel attempts).
- D1 and D3 (ternary kernels) cannot be applied to this model: Qwen is not trained
  ternary, and ternarising it afterwards loses too much quality. They only matter
  for E1 or a future ternary model. Run them last.

### 1.3 Expert deletion is a memory play, not a speed play (computed)

The 35B model at about 4.5 bits per weight is about 19.7 GB and already fits in
32 GB. Each token still reads the same 8 experts per layer whether cold experts
exist or not, so deleting them does not speed decoding. What deletion buys:

- **Room for A10.** The 27B second model is about 15.2 GB; both together are about
  34.9 GB and do not fit, so every hand-off reloads a model. Deleting enough cold
  experts could let both stay resident and make A10's hand-off nearly free. This is
  the strongest reason to run C1.
- Room for longer context, saved states, a drafter, and parallel slots (A2).

Speed comes from C6 (fewer experts per token) and C2, not from C1.

### 1.4 Per-token SSD paging needs a 99%+ hit rate (computed)

Expert size per layer for a 35B model with 128–256 experts per layer and 40–48
layers is about 2–3 MB (upper bound, since attention and embeddings are included
in the 35B). A token makes 320–384 expert choices. With fetches at about 5 GB/s
plus 0.1 ms latency:

| Hit rate | Misses per token | Added time per token | Token time today |
|---|---|---|---|
| 90% | 32–38 | 16–28 ms | 5.3–6.3 ms |
| 99% | 3–4 | 1.6–2.8 ms | 5.3–6.3 ms |
| 99.7% | about 1 | 0.5–0.9 ms | 5.3–6.3 ms |

C1's pass criterion ("20% of experts cover 90% of use") would mean a 3–5× slowdown
if used for per-token paging. Changes:

- D6's kill should be **fetch time × measured misses per token > 10% of token
  time**, not "over 5 ms per fetch".
- D6 says "about 20 MB" per expert; that is about ten times the per-layer estimate
  above. Check whether it means one expert across all layers.
- The realistic form is V5's own pivot: **page per task**, loading the expert set a
  task needs at its start.

### 1.5 Multi-token passes cost more on a mixture-of-experts model (computed)

A2 with three server slots, B1/E2 drafts and parallel candidates all put several
tokens in one pass. Each token routes to its own experts, so a pass reads the union.
With independent routing and 128 experts/8 active, 2 tokens read 1.9× the expert
bytes, 4 tokens 3.6×, 8 tokens 6.5× (`ENGINE_CODESIGN.md` §3). Real routing is
correlated, so less, but unmeasured.

- **Add to C1 (free, same hooks):** log the distinct experts per layer over windows
  of 2, 4 and 8 consecutive tokens, and across 3 parallel sequences. This decides
  whether B1's drafts and A2's slots save wall time on this model.
- **Expect** A2 with three slots to save less than 3× wall time; measure it.

### 1.6 Two arms will overstate real-world gains

- **A8 pre-solving:** bench2 repos are bug-dense by design, so finding defects in
  advance is easier than in real work. Also make sure the idle agent never sees
  hidden tests, and run one arm with the visible tests hidden too, since they can
  reveal the task. The pivot "log real requests for a week" should run in parallel,
  not only on failure; it is the only measure of real predictability.
- **A9 reflexes:** variants made by renaming symbols and changing constants make
  retrieval look strong. Add one held-out set of structurally different tasks of
  the same type.

## 2. Smaller fixes

- **A1:** also record time spent running tests; on large suites it can cancel the
  saved turns.
- **A2:** the tie-break "shortest diff" favours incomplete fixes; prefer
  "passes most generated property tests" (A4) when available, as the pivot says.
- **A10:** record load time separately; if 1.3 makes both models resident, rerun
  A10 then.
- **B2:** count forced tokens only where the model would otherwise have needed a
  pass. Forced tokens still have to be processed, but they can be batched into the
  next pass instead of costing one each.
- **C2–C6:** judge first on recorded transcripts replayed with the change
  (agreement of the top token with the unmodified model, per token). This gives
  thousands of data points, then confirm with bench2.
- **D4:** also log GPU power and clock; the 972 MHz cap suggests a power limit,
  which processor load can share.

## 3. How V5 plugs into chimera and MOSAIC

- Each V5 arm is a hypothesis in chimera's `hypothesis_queue`, with V5's pass and
  kill criteria as predicates over recorded results (`EXPERIMENT_PROGRAM.md` §1).
- `bench2/run.py` transcripts and timings go into chimera's WAL; that is also what
  Group B needs.
- Arms that pass become features: A1, A6, A7 in chimera's tool layer; A2 in
  `candidate_portfolio.py`; A3 and A10 in `route_advisor.py` plus MOSAIC's
  marginal-value controller; A4 in MOSAIC's verification cascade with the
  counterexample store; A8 in the idle pre-solver; A9 and E3 in MOSAIC's experience
  memory and procedure mining.
- Engine results (B1–B3, C, D) decide which engine phases to build
  (`ENGINE_CODESIGN.md` §4).

## 4. Revised order

1. Transcript saving, the metric changes in 1.1, then A1–A4 and B1–B3. Start the
   week of real-request logging now (A8 pivot).
2. C1 with the router-union logging (1.5), and D4 with power logging.
3. A10 after C1 (does deletion make both models resident?), then A5–A9, C2–C6 with
   transcript replay, D2, D6 with the corrected kill.
4. D1, D3 and Group E last.

## 5. What would change these conclusions

- If C1's router union stays near 1× at 4–8 tokens, drafts and slots become the main
  engine lever, ahead of skipping.
- If Kapitsa's per-token bytes are higher than 1.9 GB (for example larger scales or
  unquantised layers), the ceiling is lower and kernel work has even less room.
- If the model is closer to 22 GB than 19.7 GB in memory, deletion matters more,
  since less room is left.
