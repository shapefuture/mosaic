# Custom inference engine, co-designed with chimera and MOSAIC

Status: design proposal. Nothing here is implemented or measured yet unless it is
marked *measured* (your earlier measurements) or *computed* (arithmetic done in
this session).

## 1. The idea in one paragraph

Generic engines answer one request at a time, as fast as possible. Ours exists to
serve an orchestrator that already knows a lot before the model runs: which
tokens a grammar forces, which text is likely to be copied from the repo, which
tasks will be asked next, and which candidate outputs tests will reject. So the
engine is not mainly faster kernels. It is a small set of **interfaces that let
the orchestrator's knowledge replace forward passes**, plus kernels and memory
layout tuned for the workload the ledger actually records.

Time per task, from the orchestration layer down:

```
waiting = P(not pre-solved) × [ P(model needed) × (decisions × passes × cost_per_pass + context_read) + checking + loop ]
cost_per_pass ≈ (weights touched × bits per weight) / memory bandwidth      (decode is bandwidth-bound)
```

chimera/MOSAIC own the outer terms. The engine owns `passes` (via drafts and
forced tokens), `cost_per_pass` and `context_read`, and must report all three so
the outer layers can choose well.

## 2. Engine contract (what chimera/MOSAIC call)

| Call | Purpose | Idea it serves |
|---|---|---|
| `capabilities()` | Reports draft verification, max tokens per pass, grammar support, expert telemetry, weight format | Lets the orchestrator degrade gracefully on a plain engine |
| `prefill(tokens) -> state_handle` | KV/state for a prefix, keyed by content hash, persisted to SSD | Context never read twice; saved per-file state |
| `fork(state_handle) -> session` | Copy-on-write KV | Parallel candidates; pre-solver branches |
| `step(sessions[], drafts[], constraint)` | One weight read serves every session and every draft position. Returns accepted tokens per session | External drafts; parallel candidates share each read; forced tokens |
| `constraint` = grammar or allowed-token set | Forced tokens are appended without sampling; logits computed only for allowed rows | Grammar-forced tokens; exact vocabulary pruning |
| `priority` on every request | Interactive work preempts background work at the next pass boundary; background KV spills to SSD | Pre-solve while idle without hurting latency |
| `telemetry` per pass | Bytes read, experts hit, tokens in pass, accepted draft length, forced tokens, wall time, GPU power if available | Feeds the measured ledger; decides expert deletion and draft length |

Drafts come from the orchestrator, not the engine: a longest-match (suffix)
index over the repo and past sessions, patches retrieved from MOSAIC procedures,
and grammar-forced runs. Optionally a small drafter on spare silicon.

**Correctness invariant (gate for every engine change):** with greedy decoding,
output with drafts, forced tokens, pruning or cache reuse must be token-identical
to the plain path on a fixed prompt set, except for documented approximate modes.
Sampling uses standard speculative rejection sampling, which preserves the
output distribution. This test is the engine's stage in MOSAIC's verification
cascade; a change is promoted only if it passes and the ledger shows a speed gain.

## 3. The constraint that shapes everything: MoE and multi-token passes

Verifying k draft tokens in one pass is nearly free for a **dense** model, because
the pass is bandwidth-bound and every token reads the same weights. For a
**mixture-of-experts** model each token routes to its own experts, so a k-token
pass reads the union of their experts.

Computed (independent routing, expected distinct experts per layer):

| Experts / active | k=2 | k=4 | k=8 | k=16 |
|---|---|---|---|---|
| 128 / 8 | 1.9× | 3.6× | 6.5× | 10.3× |
| 64 / 8 | 1.9× | 3.3× | 5.3× | 7.1× |
| 256 / 8 | 2.0× | 3.8× | 7.2× | 12.7× |

Real routing is correlated between neighbouring tokens, so the true growth is
lower, but by how much is unknown for your model. Consequences:

- Long drafts on an MoE model buy little: attention and shared weights are
  amortised, expert reads are not. This is the mechanism behind "skipping and
  multi-token are substitutes" in your notes.
- The engine sets draft length per step from two measured numbers: expected
  acceptance and expected expert-union growth.
- For code edits, where drafts are long and mostly accepted, a **dense model**
  (or a dense code-specialist) may beat a larger MoE. For prose, keep MoE with
  one token per pass and expert skipping. The engine should host both and let
  the orchestrator route by task type.

## 4. Components, by phase

### Phase 1: interfaces that unlock the orchestrator (largest gain per effort)
- External draft verification in `step`, including token trees.
- Grammar constraints with forced-token runs and allowed-row logits.
- Content-addressed prefix KV with SSD persistence (radix-tree reuse). Edits
  invalidate KV after the edit point, because attention is causal; reuse is for
  shared prefixes and unchanged files placed early in the context.
- Copy-on-write `fork` and batched multi-session `step`.
- Two-queue scheduler with pass-boundary preemption.
- Per-pass telemetry.

### Phase 2: fewer bytes per pass, still exact
- Expert telemetry, then hot experts pinned in RAM and cold experts memory-mapped
  from SSD.
- Expert deletion for experts your workload never uses, with the full model on
  SSD as an exact fallback on a miss.
- KV-cache quantisation (8-bit, then 4-bit if the quality gate passes). The
  measured slowdown at 26K context comes from KV reads; quantising KV moves that
  point out roughly in proportion to the size reduction (derived, not measured).
- Weight-format layer: 4/5-bit today; your `lut.metal` ternary lookup kernels for
  ternary-trained models.

### Phase 3: approximate skipping, allowed only behind checks
- Near-zero input-column skipping, per-column precision, early exit on easy
  tokens. These change outputs, so they run only where a test or verifier checks
  the result (code with tests), never on unchecked prose.

### Phase 4: custom model (only if the ledger says the engine is the bottleneck)
- Cache-native sparse ternary model with exact bounds. Requires training a
  ternary model from scratch; post-hoc ternarisation of a normal model loses too
  much quality. Public ternary models are small (BitNet b1.58 2B4T, from memory,
  unverified). This is a compute-budget decision, not an engineering one.

## 5. Placement on one Apple Silicon machine
- GPU: the main model.
- CPU cores: suffix-index drafter, grammar engine, tests, fuzzing, indexing,
  pinned so they don't contend with decode.
- Neural Engine: optional small drafter. Unverified that it runs without slowing
  GPU decode; that is a probe, not an assumption.
- SSD: cold experts, persisted KV states, pre-solutions.

## 6. Base engine choice
Your existing engine (with `lut.metal`) is not in this repository, so I have not
seen it. Decision rule: keep it as the base only if it matches llama.cpp/ggml on
the same model and quantisation; otherwise fork ggml (Metal kernels, mmap, MoE,
grammar and speculative decoding already exist) and add the Phase 1 contract on
top. MLX is the faster place to prototype interfaces, ggml the better place for
custom kernels and memory control.

## 7. Decisive tests, cheapest first

| Test | Where | Kills | Confirms |
|---|---|---|---|
| Longest-match draft coverage on recorded transcripts | CPU, offline | < 30% of output tokens predicted | > 50% |
| Expert-union growth for k = 2, 4, 8 on your model (log router choices on real prompts) | Mac | ≈ independent-routing table above: cap drafts at 2–3 on MoE | ≤ 2× at k = 8: long drafts viable on MoE |
| Pass time vs tokens per pass (1–16) | Mac | Time grows linearly from k = 2 | Flat to k ≥ 6 |
| Expert usage skew over a week | Mac, telemetry | Flat usage: no deletion | > 30% of experts unused: delete |
| KV 4-bit quality on your benchmark | Mac | Any benchmark regression | No regression |
| Neural Engine drafter during GPU decode | Mac | GPU decode rate drops | No drop |

## 8. What is measured, computed, or assumed
- Measured (yours, not rechecked): 160 tokens/s decode, speed halved at 26K
  context, ~18% re-reads, ~15% output trimming, 1 of 36 bug hunts solved.
- Computed here: expert-union table; 160 tokens/s × 16 h = 9.2M tokens.
- Assumed: dense-vs-MoE crossover for code, KV-quantisation effect, Neural
  Engine independence, BitNet model sizes. Each has a test above.
