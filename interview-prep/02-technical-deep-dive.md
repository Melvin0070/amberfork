# 02 · Technical deep dive — know the engine cold

> This file is for *understanding*. Don't say these words out loud. For what to say, use 01 and 03.

Everything here is checked against the code at v1.1.0 (HEAD `4957a2a`). The file references are
real. The night before, open them and read each one once with this doc beside you.

---

## 1. The one-paragraph mental model

amberfork takes two agent runs: a **reference** (good) and an **observed** (bad). Each run is an
ordered list of **steps** (an LLM call, a tool call, and so on). It:

1. **Normalizes** both runs into one canonical `Run` type, whatever format they came in: plain
   JSON, its own cassettes, Claude Code or Codex transcripts, ATIF, or OpenTelemetry.
2. **Scores** every step pair with a cost in `[0, 1]`, where 0 = identical and 1 = nothing in
   common.
3. **Aligns** the two step sequences with **affine-gap Needleman–Wunsch** (Gotoh's three-state
   version). The output is a list of typed **moves**:
   - `Sync`: the two steps are paired.
   - `Log`: an extra step in the bad run.
   - `Model`: a step the bad run skipped.
4. Applies the **resync-k fork rule**: the fork is the first block of non-sync moves that is
   *not* followed by at least k=2 in-sync moves.
5. Fills a versioned `DiffResult` with the alignment, the fork and its confidence, field-level
   diffs inside paired steps, latency/token deltas, and static attribution.
6. Optionally (`--verify`) **re-executes** the bad run with the fork step's response swapped for
   the good one, N=3 times. It then uses **delta debugging** to shrink the patch to a minimal
   cause.

Separately, `record` / `replay` capture an agent's HTTP traffic to its LLM provider and serve it
back offline. Replay reports the first request the recording never saw.

---

## 2. Architecture — 11 crates and why they are split this way

```
amberfork-model   ← frozen contract: Run/Step in, DiffResult out (schema_version "0.1")
     ↑
amberfork-ingest  ← every input format → Run (pure, sync)
amberfork-align   ← THE ENGINE: cost model, Gotoh NW, fork rule, field diffs (pure, sync)
amberfork-layout  ← DiffResult → ViewModel/Document every renderer reads (terminal, HTML, web)
amberfork-record  ← HTTP proxy that writes cassettes            (async edge: tokio/axum/reqwest)
amberfork-replay  ← serves a cassette back, relays misses        (async edge)
amberfork-attrib  ← --verify: patch, re-execute, ddmin          (async, uses replay)
amberfork-judge   ← optional local-LLM narration of a fork (Ollama); never localizes
amberfork-server  ← `serve`: axum on 127.0.0.1, embedded web bundle
amberfork         ← the CLI (clap): diff, demo, serve, record, replay
amberfork-bench   ← the benchmark harness (~16k lines, ~40% of the codebase)
ui/               ← separate Leptos/WASM workspace (excluded from the main workspace)
```

**The rule that shapes the split:** engine crates (`model`, `align`, `layout`, and attribution's
pure parts) are **synchronous and pure**: no I/O, no async, no globals. `tokio`/`reqwest` live
only in the I/O-edge crates (record, replay, server, attrib's driver). It matters for four
reasons:
- **Determinism.** The benchmark promises byte-identical reproduction. A pure function from two
  runs to a diff has nothing in it that can flake.
- **Testability.** The engine is tested with plain `#[test]`s. There is no runtime and nothing
  mocks time.
- **Reuse.** `ui/` compiles `amberfork-layout` to WASM. That works only because layout pulls in
  no tokio.
- **Dependency hygiene.** The async stack sits only where it is needed. The CLI binary does link
  tokio for record/replay/serve, but the engine crates don't.

**Why `ui/` is a separate workspace.** It targets `wasm32-unknown-unknown` and builds with
`trunk`. Inside the main workspace, every `cargo test --workspace` would have to deal with the
wasm target.
- The cost is that `cargo test --workspace` doesn't cover `ui/`. CI has a separate `ui.yml`, and
  `scripts/verify.sh --full` runs both.
- This bit for real once: green locally, red in CI.

**The versioned seam.** `DiffResult` and the trace format carry `schema_version`. Every consumer
(terminal, `--json`, HTML export, web UI, bench) reads the same struct. The rule is "never fork it
per consumer; bump the version on purpose." That rule is what keeps five renderers from drifting.

Layout adds a second seam with two layers:
- `ViewModel`: semantics only, with no pixels and no ANSI.
- `Document`: the wire envelope, version "0.2". Payloads are cut at 4096 bytes on a UTF-8
  boundary, and each cut carries an address so it can be expanded on demand.

---

## 3. The data model (`crates/amberfork-model/src/lib.rs`, `diff.rs`)

- `Run { schema_version, id, task?, outcome?, steps, edges? }`.
  - `outcome` (Pass/Fail/Unknown) is **supplied by the user, never inferred from span status**.
    An HTTP-200 span inside a failed run is common.
- `Step { idx, kind, name, inputs?, outputs?, attrs, t_start?, t_end?, parent_idx? }`.
  - `kind ∈ {Llm, Tool, Agent, Other}`.
  - `inputs`/`outputs` are a `Payload`: `Text | Object | Other` (serde-untagged). They are typed
    because the engine **text-diffs strings but field-diffs objects**.
- **Timing is display-only and is never an alignment signal.** It is stored as a raw string.
  Latency differs between machines, so letting it into the cost would make the alignment depend
  on machine load.
- `edges`/`parent_idx` exist (an optional DAG), but alignment runs over the **sequence**. `nw.rs`
  never reads them. Tree/DAG alignment is deliberately deferred past v1 (#59).
- `Move { kind: Sync|Log|Model, a_idx?, b_idx?, cost, confidence }`.
  - Moves are built only through `Move::sync/log/model`, so an illegal combination of indices
    can't be represented.
- `Fork { index, a_step?, b_step?, confidence }`. `fork: None` is the designed "converged" state.
- `Attribution { mode: Static|Counterfactual, origin_step, propagation, counterfactual?, cause_label?, confidence }`.
- `Recovery`: `Recovered | NotRecovered | Unverified`. This is a tri-state on purpose (see §8).
- `WarningCode` is a closed set: `UnmappedAttributes | ContentAbsent | SchemaVersionMismatch`.

**Where "Log move / Model move" comes from.** The terms are from process mining
(alignment-based conformance checking, van der Aalst).
- A *log move* is an event in the observed log that has no counterpart in the model.
- A *model move* is a step the model expected that the log skipped.
- Here the good run plays "model" and the bad run plays "log".
- With a process-mining interviewer, use these terms. Otherwise say "insertion / deletion".

---

## 4. The cost model (`crates/amberfork-align/src/cost.rs`)

**Correct this in your head now:** the shipped default `LexicalCost` is **not tf-idf**. It is
`1 − gestalt_ratio`. Gestalt is the **Ratcliff–Obershelp** similarity, the same algorithm as
Python's `difflib.SequenceMatcher.ratio()`, computed here over **tokens** rather than characters.
Internal notes loosely say "lexical/tf-idf". If asked, say:

> *"Lexical: a token-level Ratcliff–Obershelp ratio. tf-idf and embeddings sit behind the same
> trait and would have to beat it on dev to replace it. In a fair test, embeddings tied it. A tie
> doesn't justify a model download plus nondeterminism."*

How a step becomes comparable text:
1. Text = `"{name}: {outputs}"`. **Outputs only, not inputs.** Inputs mostly echo the previous
   step's outputs, so including them double-counts and smears a divergence one step later.
2. Structured outputs are serialized as **compact JSON with keys sorted at every level**
   (`sorted_json`).
   - The workspace `serde_json` *preserves insertion order*, which byte-parity needs elsewhere.
   - So the engine can't rely on map order for determinism. It canonicalizes explicitly instead.
3. The text is capped at `TEXT_CAP = 600` characters, so huge tool dumps don't dominate the
   signal or the runtime.
4. It is tokenized into lowercase ASCII-alphanumeric runs.

The gestalt ratio:
- Find the longest common contiguous block of tokens, then recurse on the left and right
  remainders. Sum the matched lengths to get `M`.
- `ratio = 2M / (|a| + |b|)`. Cost = `1 − ratio`.

*Worked example:* `"search: census population 2020"` vs `"search: census population figures"`.
- Tokens: `[search, census, population, 2020]` vs `[search, census, population, figures]`.
- The longest block is 3 tokens and nothing else matches, so `ratio = 2·3/8 = 0.75`.
- Cost = **0.25**, which is ≤ τ = 0.3, so the pair is **in sync**.

**Why token-level and not character-level** (notebook 003):
- The token variant scored equal-or-better on every dev condition: 0.75 vs 0.70 exact on the
  noise pairs.
- It avoids `difflib`'s "autojunk" heuristic.
- It does about 36× less DP work.

**The `CostModel` trait splits into `prepare` + `cost_prepared`** (issue #16).
- Each step is tokenized once (O(n+m)), and the O(n·m) cell loop only scores.
- Before the split, every cell re-tokenized both steps.
- Measured on 1000 steps: 12.18 s → 8.18 s, about −33% (notebook 023).

The contract for any cost model: **deterministic, symmetric, and in `[0,1]`**, because the τ
thresholds compare against costs directly.

**Cost-model history (notebooks 001–003)**, for the "why not embeddings" question:

| arm | exact |
|---|---|
| spike (seed 42, n=20 noise pairs): lexical | 0.70 |
| spike: tf-idf | 0.65 |
| spike: small static embeddings (potion-8M) | 0.50 |
| spike: structural (name/kind only) | 0.00 |
| fair test (002): BGE-small-en-v1.5 | 0.53 |
| fair test: lexical | 0.50 |
| fair test: tf-idf | 0.53 |

- The fair test is a statistical tie. BGE was more stable across seeds.
- Decision: lexical by default. It is deterministic, has zero dependencies, and needs no model
  file. Embeddings stay behind the trait with the bar "beat lexical on dev".
- Structural is "confidently wrong": 0/4 in its top confidence bin, because agent names cycle.

---

## 5. The aligner — Gotoh affine-gap Needleman–Wunsch (`nw.rs`)

### Why sequence alignment at all
- The naive diff is **positional**: step i against step i. One inserted retry at step 3 shifts
  every later index, so a positional diff reports "everything differs from step 3 on".
- Agents retry, reword and detour constantly.
- Alignment finds the cheapest pairing of the two sequences **allowing insertions and
  deletions**. A retry becomes one `Log` move, and the runs re-synchronize after it.
- Spike evidence: positional scored 0.85 exact in the no-noise control and 0% with noise. **The
  aligner's value is tolerance to non-determinism.**

### Why *global* (Needleman–Wunsch) and not *local* (Smith–Waterman)
- Both runs attempt the same task from start to end, and every step must be accounted for: each
  step appears in exactly one move.
- Local alignment finds the best-matching sub-region. It would ignore a divergent tail, and that
  tail is exactly what we're looking for.

### Why *affine* gaps
- Linear gap cost: k gapped steps cost `k·g`.
- Affine gap cost: `open + (k−1)·extend`. With open = 0.6 and extend = 0.3, a 2-step detour costs
  0.9, not 1.2.

**A retry or detour is one event**, so its second and later steps should be cheaper than opening
a new gap. Otherwise one detour "shreds" into scattered mismatches across the run, and the fork
rule sees many small blocks instead of one. Validation enforces `gap_ext ≤ gap_open` (the "affine
premise").

**Honesty point:** there is **no affine-vs-linear ablation** and **no gap sweep**. The 0.6/0.3
values came from the spike's dev grid (notebook 001) and were frozen in `bench/params.toml` on
2026-07-09. If asked "did you measure affine against linear?":

> *"No. Affine was a design prior from bioinformatics, for the retry-is-one-event reason. I spent
> my measurement budget on what I was least sure of: the fork rule, the cost model, the window.
> An affine-vs-linear ablation is a cheap experiment I'd add."*

### The recurrence (memorize it; you may be asked to write it)
There are three DP tables over `(n+1)×(m+1)`. `c(i,j)` is the cost of pairing `a[i-1]` with
`b[j-1]`.

```
S[i][j] = c(i,j) + min(S[i-1][j-1], A[i-1][j-1], B[i-1][j-1])    # ends in a sync
A[i][j] = min(S[i-1][j] + open, A[i-1][j] + ext)                  # ends gapping a  (Model move)
B[i][j] = min(S[i][j-1] + open, B[i][j-1] + ext)                  # ends gapping b  (Log move)

S[0][0] = 0;  A[i][0] = open + (i-1)·ext;  B[0][j] = open + (j-1)·ext;  all else = ∞
answer  = min(S[n][m], A[n][m], B[n][m])
```

One simplification: a gap state is entered only from S or from itself, never directly from the
other gap state. So a Log run followed by a Model run must pass through a sync. This is the
standard Gotoh simplification, kept from the spike.

### Key consequence of the numbers
- A completely different pair costs at most 1.0.
- One Log move plus one Model move costs at least 2 × 0.6 = 1.2.
- **So the aligner never prefers two gaps over a substitution.** A mismatch shows up as a
  **`Sync` move with a high cost**, and the fork rule's τ (0.3) is what declares it "not really in
  sync".
- There is no separate substitute move. A high-cost sync *is* the substitution.

### Worked example (it is a unit test: `extra_observed_step_is_a_log_move`)
Costs are 0 if the names are equal, else 1. `a = [plan, search, answer]`,
`b = [plan, retry, search, answer]`.
- Aligned: `Sync(plan) · Log(retry) · Sync(search) · Sync(answer)` = 0 + 0.6 + 0 + 0 = **0.6**.
- Positional: search↔retry 1, answer↔search 1, plus a gap for answer 0.6 = **2.6**.

### Tie-breaking and the self-align invariant
Ties prefer `Sync`, then the Model-side gap. As a result, **a run diffed against itself is pure
sync, cost 0, no fork.** A proptest pins this for arbitrary runs.

### Traceback
There are no pointer matrices. At each cell, the traceback recomputes which predecessor produced
the minimum. That saves a pointer table, but all three DP tables are still kept, so this is not
linear space.

### Confidence on moves
- **Sync move:** `confidence = 1 − cost`, i.e. the similarity.
- **Gap move:** `confidence` = the **minimum cost between the gapped step and any step on the
  other side**. Read it as "even its closest counterpart looks this different." A gapped step
  with a near-twin on the other side gets low confidence ("maybe not really extra").

### Complexity (you WILL be asked)
- **Time:** O(n·m) cells × the cost of one cell.
  - A cell is a gestalt ratio over up to about 600 characters of tokens, so it is far from O(1).
    That is why 2000×2000 takes about 35 s, not milliseconds.
  - The gestalt DP is about two-thirds of the per-cell cost.
- **Memory:** four `f64` matrices (the cost matrix plus three DP tables) of about n·m cells each.
  - At 2000×2000: 4 × 4M × 8 B ≈ 128 MB, against a measured peak of 152 MB. The model matches the
    measurement.

Measured (notebook 090, Apple M5, release build, through the shipped binary):

| steps per side | time | peak memory |
|---|---|---|
| 100 | 90 ms | 11 MB |
| 500 | 2.4 s | 24 MB |
| 1000 | 8.3 s | 56 MB |
| 2000 | 35 s | 152 MB |
| 5000 | 4.6 min | 789 MB |

The earlier projection for 5000 steps (3.4 min / 600 MB) was optimistic, and the notebook records
that.

**Guard:** `--max-steps` (default 2000) refuses a longer run *before allocating*.
- The check lives inside `align()`, so no caller can forget it.
- The error message names the override flag.

### How you would scale it (have this ready, unprompted if there's time)
1. **Banded alignment.** Fill only cells within w of the diagonal, giving O(n·w).
   - Two runs of one task stay near the diagonal until the fork.
   - The risk is a long detour leaving the band. Adaptive band doubling handles that.
2. **Hirschberg divide-and-conquer.** O(n+m) memory for about 2× the time. This fixes the real
   wall: memory runs out before time does.
3. **Cheaper cells:**
   - a cheap prefilter (name equality or MinHash) before the expensive ratio;
   - token interning, so the DP compares `u32`s instead of `String`s;
   - no per-row `Vec` allocation in `longest_match`;
   - `f32` storage.
4. **Parallelize the cost matrix** with rayon. Cells are independent, so the result stays
   deterministic. The DP itself can be parallelized along anti-diagonals.
5. **Anchor-and-chain**, as genome aligners such as MUMmer do. Find exact-match anchor steps and
   align only between anchors.

---

## 6. The fork rule — resync-k (`fork.rs`)

How the rule works:
1. A move is **in sync** if `kind == Sync && cost ≤ τ` (τ = 0.3).
2. Walk the alignment and group consecutive not-in-sync moves into **blocks**.
3. For each block, count the in-sync moves immediately after it. If there are ≥ k (k = 2), the
   block was a **benign blip** (a retry or a rewording) and is skipped.
4. **The fork is the first block that is not followed by k in-sync moves.**
5. If every block recovers, the result is `None`, meaning **converged**. That is a designed
   state, not an error.

Why k=2 (notebook 002, 3 seeds × 3 noise levels, mean exact):

| rule | mean exact |
|---|---|
| first non-sync move | **0.00 in all 9 configs**, even with an oracle-optimal threshold |
| k = 1 | 0.05–0.07 |
| **k = 2** | **0.47–0.50** (±1: 0.72–0.85) |
| k = 3 | 0.28–0.42 |

- **First non-sync move:** under benign noise, the first non-sync move is almost always a retry
  or a rewording.
- **k=1:** a single accidental sync inside a divergent tail "forgives" the real fork, so the fork
  is reported too late.
- **k=3:** a real recovery after a short blip doesn't count, so the blip gets reported as the
  fork, too early.
- **τ = 0.3** sits in the middle of a plateau (0.2–0.4 scored identically on dev). It is a stable
  choice, not a knife-edge.

Outside support (notebook 002): Who&When, AgenTracer, CausalFlow and CHIEF all define the
decisive error by **non-recovery**. The mechanism is the same idea as BLAST's **X-drop**: stop
extending once the score falls too far and doesn't come back.

**Fork confidence:** `(evidence − τ) / (1 − τ)`, clamped to [0,1]. Evidence is the sync cost, or
a gap move's distance to its nearest counterpart.
- On dev, hits averaged 0.476 confidence and misses 0.141 (r = 0.563).
- On the sealed test, the exact-hit rate climbs **0.08 → 0.57 → 0.60 → 1.00 → 1.00** across
  confidence bins. That is calibrated.
- Counter-examples to own:
  - on the perturbation corpus, all 25 hits had confidence < 0.4;
  - on TRAIL↔HAL there was a *wrong* answer at 0.97 confidence.

### The no-common-ground guard (notebook 087)
- **The problem.** If **no move** is in sync, `find_fork` would return "fork at block 0" with high
  confidence (0.97 on one pair). That describes two unrelated runs, not a located fork.
- **The fix.** `has_common_ground()` is now checked first. `diff` **exits 2 with "no common
  ground"**, and `--allow-unrelated` overrides.
- *API detail worth mentioning:* the guard is a **separate pure function, not a new field or
  enum variant in `DiffResult`**. Adding one would have broken the crates already published at
  1.0.0, so semver discipline shaped the API.
- **No effect on the headline.** All 16 table rows came out byte-identical, and the guard fired
  on 0 of the 35 test pairs.
- **Where it changed results.** The engine now abstains where it used to guess: 21/23 TRAIL↔HAL
  pairs and 3/4 Mode A′ pairs.
- **Known loss.** A run that diverges at its first step and never re-syncs looks like two
  unrelated runs, so it gets refused too. `replay` reports that case properly ("diverged at
  exchange 0").

---

## 7. Field diffs, deltas, static attribution

**Field diffs** (`field_diff.rs`):
- Computed only for `Sync` moves, since gaps have no counterpart.
- Compared on the JSON wire value, so `Text("x")` equals `Other("x")`.
- Paths look like `outputs.policy.version`.
- Arrays are leaves. Element-wise array alignment is "its own problem".
- Equal payloads emit nothing, so a self-diff has zero field diffs.

**Deltas** (`deltas.rs`):
- Latency and token differences, for the whole run and at the fork.
- The RFC3339 parser is hand-written (Z-suffixed UTC only) to avoid a dependency. Anything else
  degrades to "no signal", never a parse error.
- No dollar cost. That would need a price table, which is its own decision.

**Static attribution** (`attribution.rs`):
- Origin = the fork's observed step. Propagation = every observed step after it.
- Confidence = the fork's confidence: "this mode adds no evidence, so it must not claim any."
- It can't tell a carried error from an independent downstream error. That is what `--verify`
  is for.

---

## 8. `--verify`: counterfactual re-execution + delta debugging (`amberfork-attrib`)

```
DiffResult + good/bad cassettes
 └ patch (pure): in the BAD cassette, replace the fork step's RESPONSE with the GOOD run's response
    └ re-execute ×N (I/O): ReplayServer serves the patched tape; the agent re-runs against it;
       after the patch, requests that miss the tape are relayed LIVE to the real provider
       └ oracle (pure): diff(good, re-run) with the SAME engine; no fork ⇒ Recovered
          └ consensus: strict majority of conclusive runs ⇒ Recovered / NotRecovered; tie ⇒ Unverified
```

Design points:
- **Only responses are patched, never requests.** Change what the world told the agent, then
  watch what the agent does next.
- **The patch is the *whole* response body.** Recording turns each exchange into one step whose
  outputs are the whole response, so that is the smallest honest unit.
- **"Recovered" means the same thing as "converged".** The oracle reuses `diff` and the resync-k
  rule. There is deliberately no second definition that could drift.
- **A re-run that never reaches the patched step is `Inconclusive`** and doesn't vote. It says
  nothing about the patch.
- **The verdict is a tri-state, not a boolean.**
  - N=3 re-runs by default (`--runs`).
  - A strict majority of the conclusive runs decides.
  - A tie, including all-inconclusive, is `Unverified`.
  - It never fabricates a verdict the runs didn't agree on.
- **Only two-sided (Sync) forks are patchable.** A Log/Model fork has no good response to graft,
  so its attribution stays `Static`, honestly unverified.
- **The agent is a seam** (the `AgentDriver` trait). Production spawns `-- <cmd>`; tests use an
  in-process agent, so the whole test suite stays offline.

### Delta debugging (`ddmin.rs`)
**The candidate set** is the fork step plus the unbroken run of downstream **sync** moves. It
stops at the first one-sided move, because you can't serve a branch you can't set.

**The question:** what is the smallest subset of those steps whose patch still recovers the run?

It is Zeller & Hildebrandt's **ddmin**, re-pointed. Classic ddmin keeps *failure* invariant while
shrinking a failing input; here the invariant is *recovery*.
1. **Precondition.** Patch the whole set.
   - Not recovered → `Persisted`: the cause isn't in this region.
   - Unverified → `Inconclusive`.
   - In either case, no cause is reported.
2. **Try blocks.** Split the set into `g` blocks, starting at g=2. If one block alone recovers,
   keep it and reset g=2.
3. **Try complements.** Otherwise, if some complement recovers, drop that block and set
   g = max(g−1, 2).
4. **Refine.** Otherwise double g, until g ≥ |set|. The result is **1-minimal**: dropping any
   single element loses recovery.

Properties:
- **Inconclusive never reduces.** An unstable oracle can fail to minimize, but it can never
  mis-minimize.
- **Cost.** A single cause takes O(log n) oracle calls; a test asserts **≤ 3·⌈log₂ n⌉**.
  Multiple independent causes are quadratic in the worst case. That is why this is ddmin and not
  binary search: bisection assumes one cause and would miss a second.
- **Confidence** = conclusive runs ÷ total oracle calls, i.e. how stable the oracle was.
- **A bug caught in review.** Candidates must *stop* at the first one-sided move (`map_while`,
  not `filter_map`). `filter_map` would skip the gap and keep patching past an unpatchable step.
- **Output.** The minimal set becomes **origination**; the rest of the region becomes
  **propagation**.
  - This can pull an independent downstream fault into the cause, where static mode would have
    called it "propagation".
  - `origin_step` is the earliest cause step. Reporting multiple origins is a known deferral.

### The 87% number — exactly what it is (notebooks 079/080)
**The agent.** A toy two-turn agent (`crates/amberfork/tests/fixtures/verify_agent.py`):
- Turn 0 names a fruit. Turn 1's prompt embeds turn 0's answer and names a colour.
- Model: `smollm2:135m` on a **local Ollama** at **temperature 1.4**. Good and bad runs therefore
  diverge through *real sampling variance*, not a scripted difference.
- "Real-provider" means a real LLM behind a real HTTP provider, with a live relay after the
  patch. It does not mean a stub.

**The setup.** 15 pairs, `--runs 3`. All 15 forked on the first attempt, and all 15 forks were
two-sided.

**The result.**
- **13/15 Recovered** (0.867, Wilson [0.62, 0.96]), **2 NotRecovered**, **0 Unverified**.
- All 15 votes were unanimous, 3/3.
- Forks landed at step 0 in 10 pairs and at step 1 in 5.
- Propagation was `[1]` whenever the origin was 0, and `[]` when the origin was 1. So ddmin is
  tracking the fixture's real dependency structure.

**The 2 NotRecovered.**
- Both had origin 0. Patching the fruit fixed step 0.
- But step 1 is *its own* temperature-1.4 draw, so the re-run named a different colour anyway.
- A sufficient cause and a non-recovering re-run aren't a contradiction: there are two
  independent sources of randomness. That is why the verdict is a tri-state.
- The notebook calls this explanation "likely, not directly observed".

**Not measured:** accuracy against a known ground-truth cause. The one corpus with a known cause
puts the fault in local agent code, and a patched *network response* can't reach local code.

**Testing:** there is one `#[ignore]`d real-Ollama end-to-end test. It asserts the mode and the
run count but never the verdict, because the verdict is legitimately non-deterministic.

---

## 9. record / replay (`amberfork-record`, `amberfork-replay`)

### record
- **Proxy.** Binds on `127.0.0.1:0` using axum with a fallback route, so any path works.
- **Agent launch.** Runs your agent as a child process (`-- python agent.py`). Only the env
  var(s) named by `--base-url-env` are overridden to point at the proxy; everything else is
  inherited.
- **Forwarding.** Every request goes to `--upstream` through reqwest over **rustls**. That avoids
  system OpenSSL, so the binary stays a single file. An upstream failure becomes a 502 to the
  agent.
- **Cassette format.** Each request/response pair is written as an **exchange**:
  `{cassette_version, id, exchanges:[{idx, request{method,path,headers,body}, response{status,headers,body}}]}`.
- **Privacy.**
  - Cassette headers are an **allowlist**: request `content-type` and `accept`, response
    `content-type`. API keys never reach the file.
  - It is an allowlist rather than a denylist because a denylist would leak the *next*
    provider's credential header.
  - **Bodies are stored raw and unredacted** by design. There is a stderr warning and a privacy
    section in the docs; redaction is deferred.
- **Exit code.** `record` exits with **the agent's** exit code, so it is transparent in scripts.
  Only setup failures exit 2.
- **Normalization.** Each exchange becomes one `Llm` step named after the request's `model`
  field. Outputs = the whole response body, and `attrs.status` = the HTTP status (a 200 vs a 429
  is a real fork). Provider message schemas are deliberately not parsed.

### replay
- **What it does.** Binds a loopback server over the cassette, runs the agent against it, and
  answers each request from the tape.
- **Matching** (`replay.rs::lookup`) uses only **(method, path+query, body)**:
  - **Headers are ignored.** They carry the API key and per-session noise.
  - **JSON bodies are compared by value**, so reordered keys still match.
  - **Tool-call IDs are canonicalized** (`canon.rs`). SDKs mint fresh IDs on every run
    (`call_…`, `toolu_…`); without this, every turn after the first tool call would miss.
    - IDs are rewritten to positional tokens by first appearance. This *preserves linkage*:
      which result answers which call.
    - The rule is deliberately narrow. `id` is normalized only inside an object typed
      `tool_use`/`function`, so a real record id inside tool arguments still counts as a
      divergence.
  - Nothing else is normalized: no timestamp stripping, no `stream` flag handling, no clock or
    seed virtualization.
- **Divergence.** The first miss is the divergence: exit 1, naming the exchange. With
  `--upstream`, misses are relayed live and appended to a re-executed tape, which `--out` writes.
- **Exit codes.**
  - 0 = followed: no miss *and* every recorded exchange was served.
  - 1 = diverged, *or* the agent stopped short.
  - 2 = trouble.
- **Ordering.** The server holds an async mutex across each answer, so requests are **serialized
  on purpose**. The re-executed tape's order is the answer order.

### Known limitations to own (good "what would you improve" answers)

✅ **Bug found and fixed while preparing this pack** (the fix isn't committed yet).
- **The bug:** the replay server cut the agent's headers down to the cassette allowlist *before*
  forwarding, so on a live relay (`replay --upstream`, `diff --verify`) the API key never reached
  the provider. Ollama needs no key, so it never showed.
- **The fix:** the server keeps every header. The allowlist now runs in `ReplayProxy::answer`,
  where the turn is written to the tape. `LiveUpstream` drops only hop-specific headers: `host`,
  framing headers, and `accept-encoding` (the client can't decompress).
- **The tests:** two new tests go through the real listener. One checks the key reaches the
  provider. The other checks it never reaches the tape.

The other limitations:
- **Repeated identical requests.** `lookup` returns the **first** matching exchange and **never
  consumes it**. If an agent sends the *same* request twice expecting different answers (polling,
  or a retry after a 429), both get the first response. A consume-once queue per request key
  would fix it.
- **Linear lookup.** Each lookup scans the tape and re-canonicalizes the recorded bodies, so it
  costs O(tape) per request. That is fine at tens of exchanges. For big tapes, precompute a map
  from canonical body hash to a queue of responses.
- **SSE.** Bodies are fully buffered, so an **SSE stream** is recorded and replayed as one blob.
  The content is faithful; the timing isn't.
- **Replay doesn't test the model.** Responses come from the tape, so a model upgrade with
  unchanged prompts replays clean.
- **Requests must be reproducible.** A prompt containing the current time diverges at exchange 0.
- **Other fresh opaque IDs** (such as OpenAI Responses `fc_…` item ids) aren't normalized.

### Why replay became the product (the pivot, notebooks 082–089)
- Diffing two *independent* runs forks on ~97% of Terminal-Bench pairs where **both runs
  passed**. So its alarm carries no information.
- Replay makes the second run *the same run* until the agent's own behaviour changes.
- On a longer agent (11–20 exchanges):
  - replay raised 0/35 false alarms, against 56/70 for a live diff;
  - replay caught 105/105 injected changes at the exact exchange (exchanges 1 to 19).
- Even the trigger came from the protocol. Notebook 082 noticed that the CI doc's gate argument
  assumed a `replay` verb that didn't exist yet; at that point the replay crate was only a
  library.

---

## 10. Ingest — many formats, one `Run`

Format detection lives in the CLI (`crates/amberfork/src/load.rs`). It probes the input's shape in
this order:
1. OTLP: `resourceSpans` is present.
2. Cassette: `cassette_version` is present.
3. Claude Code jsonl: `type` + `sessionId`.
4. Codex: `session_meta`.
5. ATIF: `schema_version` starts with `ATIF-`.
6. Otherwise: canonical JSON.

TRAIL, HAL, Who&When and TapeAgents adapters also exist, but **only the benchmark harness can
reach them**, not `amberfork diff`.

Notable choices:
- **Strict model, forgiving loader.**
  - Unknown step fields go into `attrs`, with an `UnmappedAttributes` warning.
  - Empty steps get `ContentAbsent`.
  - Errors are classified (JSON Lines? valid JSON of the wrong shape? a parse error?) and link to
    the format docs.
- **Claude Code.**
  - Every assistant step is named `"assistant"`, and the model id goes into attrs. That way a
    **before/after model bump still aligns**.
  - `tool_use` + `tool_result` are paired by id into one Tool step.
  - An unparseable line is an *error*, not a skip, because dropping a line would move the fork.
- **Codex.** Reads only `response_item`; reading `event_msg` too would double every message.
- **OTLP.**
  - Groups spans by `traceId` and sorts by start time, with wire position as a stable tiebreak.
  - Picks `gen_ai.*` vs OpenInference per export by majority vote.
  - `--trace-id` picks one trace out of a multi-trace export.
- **HAL.** Keeps only the `model`/`messages` input keys, so an auth token in `extra_headers`
  can't leak into a fixture.
- **Never** read pass/fail from span status.

---

## 11. Serving, UI and the judge

**`serve`:**
- Binds **127.0.0.1 only**.
- Has a **DNS-rebinding guard**: middleware rejects any `Host` header other than `localhost` /
  `127.0.0.1` / `[::1]` with a 403. Without it, a malicious page could point its own domain at
  127.0.0.1 and read your traces from the browser.
- `/api/document` is serialized once at startup and served with a strong ETag (sha256), so a
  reload gets a 304.
- `POST /api/payload` returns the full text of a truncated slot on demand.
- `BundleMissing` is checked **before** binding, so a failure never claims a port. In a dev
  checkout `ui-dist/` is empty, so `serve` exits 2; a test asserts this.

**The UI and exports:**
- The web UI is Leptos (WASM, client-side render) and is tested via SSR on the host.
- `--html` writes a self-contained HTML file with no JavaScript. It is hand-rolled, which keeps
  Leptos out of the shipped binary.
- The visual system (`DESIGN.md`): "Sameness recedes. Divergence glows."
  - Amber is the only accent colour.
  - Red/green appear only in the content-diff pane.
  - The fork also has a non-colour cue, for accessibility.

**The judge (`--judge local`):**
- A local Ollama model *narrates* the fork, seeing only a ±2-step window.
- It is structurally **unable to relocate the fork**:
  - the prompt forbids step numbers;
  - the fork index is filled in by the caller and never parsed from model output;
  - a `ground()` check rejects any explanation whose index disagrees with the engine's.
- Its output is labelled "AI (unverified)" and never affects `--json` or the exit code.

---

## 12. Quality engineering

**Test inventory:**
- **~717 `#[test]`/`#[tokio::test]` attributes**, 235 of them in the bench crate.
- 14 insta snapshots.

**What the tests pin:**
- **Self-alignment (proptest).** `crates/amberfork-align/tests/self_align.rs` asserts that, for
  arbitrary runs, self-alignment is all-sync with no fork.
- **Coverage invariant.** Unit tests assert that each index appears exactly once, in order, on
  every alignment shape.
- **Terminal output.** insta snapshots pin it in its no-colour form, since `NO_COLOR`/`TERM`
  affect rendering. A test checks that plain output = coloured output with the escapes stripped.

**The bench gate is a test.** `crates/amberfork-align/tests/chimera_parity.rs` runs inside the
ordinary `cargo test --workspace`. It isn't a separate job and it is never `#[ignore]`d.
- It re-scores the committed dev fixtures and must reproduce the pinned per-seed numbers: seed 42
  → 6/8, 43 → 2/7, 44 → 6/10 exact.
- Two guards ride with it:
  - `blind_cost_model_fails_the_bar` proves the fixtures still discriminate.
  - `default_params_match_frozen_config` pins the code defaults to `bench/params.toml`'s hash.

**CI jobs:**
- `checks`: smoke test, fmt, clippy `-D warnings` (clippy doubles as the type check), and tests.
- `msrv`: `cargo +1.88 check --locked`. It was added after the declared MSRV was once wrong.
- `deny`: licences, advisories, and wildcard bans.
- `ui.yml`: wasm clippy, SSR tests, and the trunk build.
- `ci-gate-example.yml`: runs the docs' CI recipes for real and asserts their exit codes.

**Byte-parity:**
- `bench/params.toml` is hashed by its *bytes*, and every published table names the hash.
- Sealed result docs are never rewritten. The headline aggregate is rebuilt from the three
  per-seed docs and byte-compared.
- The GAIA sanitizer reproduces CPython's `json.dumps(indent=1)` byte for byte. That is why
  `serde_json` has `preserve_order`.

**Release** (`release.yml`, triggered by a `v*` tag):
- **5 targets**, each built natively on a runner of its own architecture, so the smoke test
  really runs the binary: macOS aarch64/x86_64, Linux x86_64/aarch64, Windows x86_64.
- Build order: trunk-build the web UI, copy it into `amberfork-server/ui-dist/`, embed it via
  `rust-embed`, then `cargo build --release`.
- Smoke tests:
  - `--version`;
  - `demo` must exit 1;
  - `serve --demo`, then curl the page and `/api/document`.
- Packaging: a guard that the tag matches the workspace version, a `cargo package` dry run,
  tarballs plus sha256, then a GitHub release.
- **crates.io publishing is a manual `cargo publish` from Linux.** It is not part of the
  workflow.

**Release war stories** (good for "tell me about a bug"):
- **v0.9.0 was never published.** `include_str!("../../../ui/index.html")` reached outside the
  crate root, so the CLI crate couldn't be packaged, and CI's `--list` check couldn't see the
  problem. Fixed by moving the CSS into `amberfork-layout` and shipping v0.9.1 (notebook 067).
- **A runner label hung.** A `macos-13` runner label queued silently for about 20 hours
  (notebook 073).
- **A partial publish.** The v1.1.0 workspace publish stopped at the 7th crate, and its error
  text was lost to output filtering (notebook 097).

---

## 13. Rust-specific things they may poke at

- **Edition 2024, MSRV 1.88.** Let-chains need 1.88. The MSRV job exists because 1.85 was once
  declared by mistake.
- **Native async traits** (return-position `impl Future`, no `async-trait` crate) for
  `AgentDriver`/`Upstream`. Implementations are chosen at compile time: no `dyn`, no boxing per
  call.
- **`#[non_exhaustive]`** on public error enums, so variants can be added without a breaking
  change.
- **`#[must_use]`** where ignoring a result would be a bug, e.g. `has_common_ground`.
- **Validation at the boundary.** Param structs are plain data, and `validated()` returns
  `Result<Self, ParamError>`. The engine never panics on user values.
- **Total functions.** Deserialized input is accessed with `.get()` instead of indexing, so an
  out-of-bounds index becomes `None`, never a panic.
- **Dense row-major `Matrix`.** One `Vec<f64>` instead of `Vec<Vec<f64>>`: one allocation, and
  cache-friendly.
- **`serde_json` `preserve_order`** is load-bearing for byte-parity. The engine doesn't rely on it
  for determinism; it sorts keys explicitly when building comparison text.
- **`[workspace.dependencies]`** keeps one version of each shared dependency, so the frozen
  contract never ends up with two serde versions.
- **tokio features.**
  - At the workspace level, tokio has only the `net` feature. The CLI adds `rt`, `process` and
    `time`.
  - `time` is load-bearing: without it, reqwest's `connect_timeout` panics. That was caught by
    hand (notebook 055).
- **Runtimes.**
  - Each verb gets its own current-thread runtime.
  - `record` runs the agent as a `tokio::process` child so the proxy isn't starved.
