# 04 · Whiteboard drills — practise these with a pen

Do each drill on paper, against a timer, at least twice before the interview. The numbers below
were computed with the same recurrence the code uses (`crates/amberfork-align/src/nw.rs`), so you
can check yourself.

---

## Drill 1 — The 60-second picture (draw this first in any deep-dive)

```
good (a):  [plan] [search] [fetch policy v3] [answer ✓]
              |       |            ╳
bad  (b):  [plan] [retry] [search] [fetch policy v1] [answer ✗]
              sync   LOG    sync      ↑ FORK (high-cost sync, never re-syncs)
```
Say while drawing: "These steps match, so they're grey. This retry is just an extra step, and
right after it the runs match again, so it's harmless. Here both runs fetch the policy, but they
got different versions, and after this point they never match again. So this is where they
split, and the tool highlights it in amber."

---

## Drill 2 — Fill the affine-gap DP by hand

`a = [plan, search, answer]` (good), `b = [plan, retry, search, answer]` (bad).
Cost 0 if the names match, else 1. Open = 0.6, extend = 0.3.

Recurrence (write it first):
```
S[i][j] = c(i,j) + min(S, A, B)[i-1][j-1]
A[i][j] = min(S[i-1][j] + 0.6, A[i-1][j] + 0.3)     # skip a step of a  → Model move
B[i][j] = min(S[i][j-1] + 0.6, B[i][j-1] + 0.3)     # skip a step of b  → Log move
```

Answer (check yourself):
```
S            -   plan  retry search answer
     -       0     ∞     ∞     ∞     ∞
  plan       ∞   0.0   1.6   1.9   2.2
search       ∞   1.6   1.0   0.6   1.9
answer       ∞   1.9   1.6   2.0   0.6   ← S[3][4] = 0.6

B (Log)      -   plan  retry search answer
     -       ∞   0.6   0.9   1.2   1.5
  plan       ∞     ∞   0.6   0.9   1.2   ← B[1][2]: opened from S[1][1]=0
search       ∞     ∞   2.2   1.6   1.2
answer       ∞     ∞   2.5   2.2   2.5

A (Model)    -   plan  retry search answer
     -       ∞     ∞     ∞     ∞     ∞
  plan     0.6     ∞     ∞     ∞     ∞
search     0.9   0.6   2.2   2.5   2.8
answer     1.2   0.9   1.6   1.2   2.5
```
Traceback from min(S,A,B)[3][4] = S = 0.6:
- answer↔answer (sync, came from S[2][3]=0.6)
- search↔search (sync, came from B[1][2]=0.6)
- **retry = Log move** (B opened from S[1][1])
- plan↔plan (sync)

Result: `Sync · Log · Sync · Sync`, total 0.6.

Points to say out loud:
- "Ties prefer sync, so identical runs come out as pure sync."
- "There's no pointer matrix. The traceback recomputes which state produced the minimum."
- "Memory is three DP tables plus the cost matrix, which is why 2000 steps use about 150 MB."

**Variation they might ask:** make the detour 2 steps (`retry, retry`). Then the Log run costs
0.6 + 0.3 = 0.9, not 1.2. That's the affine payoff.

---

## Drill 3 — Run the fork rule on a move list

τ = 0.3, k = 2. Moves with costs:
```
#   0     1     2     3      4     5     6     7      8     9
   S.0   S.1   L     S.05   S.0   S.8   S.9   S.1    S.7   S.9
```
Classify in-sync (Sync and cost ≤ 0.3):
```
   ✓     ✓     ✗     ✓      ✓     ✗     ✗     ✓      ✗     ✗
```
Walk the blocks:
- **Block {2}**: followed by #3 and #4, both in sync, so 2 ≥ k. **Benign** (the retry).
- **Block {5,6}**: followed by #7 only (1 in-sync move), then #8 breaks. 1 < k. **FORK at move 5.**

Confidence = (0.8 − 0.3)/(1 − 0.3) ≈ **0.71**.

What the other rules would say:
- "First non-sync": move 2, the retry. **Wrong.**
- k=1: block {5,6} is forgiven by #7, so the fork moves to block {8,9}. **Too late.**

---

## Drill 4 — Gestalt ratio by hand

`"fetch: refund policy v3 30 days"` vs `"fetch: refund policy v1 14 days"`.

Tokens:
- `[fetch, refund, policy, v3, 30, days]`
- `[fetch, refund, policy, v1, 14, days]`

Steps:
1. The longest block is `fetch refund policy` (3). Recurse on the right side: `[v3, 30, days]`
   vs `[v1, 14, days]`. That has `days` (1) in common.
2. M = 4, so ratio = 2·4/12 = 0.667 and cost = **0.333**.
3. 0.333 > τ = 0.3, so the pair is **not in sync**.

Tell them: "So a version bump plus changed numbers just barely crosses τ. That's why τ is a
plateau choice; in the 0.2–0.4 range, results on dev were identical."

---

## Drill 5 — ddmin trace (explain why it isn't binary search)

Candidates `0..5` (6 patchable steps from the fork onward). The partition rule is the code's:
`block i = subset[i·len/k .. (i+1)·len/k]`.

**Single cause {2}: 6 oracle calls**
```
patch [0..5]      recovers   (precondition)
patch [0,1,2]     recovers   → keep it, g=2
patch [0]         no
patch [1,2]       recovers   → keep it
patch [1]         no
patch [2]         recovers   → {2} is 1-minimal
```

**Two causes {1,4}: 26 oracle calls**
- At g=2, both halves fail on their own (bisection gives up here).
- ddmin refines to g=4. The complement `[1..5]` recovers.
- It keeps shrinking to `[1,4,5]`, then `[1,4]`.
- Result: **{1,4}**, so both causes are found.

Talking points:
- "Each oracle call is 3 real agent re-runs for the majority vote, so call count is the cost."
- "**An improvement I'd make:** there's no memoization. The two-cause trace re-tests `[3,4,5]`,
  `[4]` and `[1]` several times. At g=2 the complement equals the other block, so that's a
  duplicate call too. A cache of tested subsets would cut this a lot. The subtlety is the
  non-deterministic oracle: a cached 'no' is evidence you might want to re-sample. A sound
  middle ground is to cache conclusive verdicts only."
- "Inconclusive is treated as 'not recovered', so noise can stop a reduction but never cause a
  wrong one."

---

## Drill 6 — System design: "Scale amberfork into a hosted service"

Spend 5 minutes on it, structured like this:

**Requirements.**
- Ingest traces from many agents (OTel).
- Let users pick or auto-pick a reference run.
- Diff on demand and in CI.
- Show a UI.
- Alert on regressions.

**Components.**
1. **Ingest:** an OTLP endpoint into a queue (Kafka/SQS). Normalize to `Run` with the existing
   adapters, then store it.
   - Run metadata (task, agent version, outcome) goes in Postgres.
   - Step payloads go in object storage, content-addressed by sha256 to dedupe repeated tool
     outputs.
2. **Reference selection:** for each (agent, task) keep a set of passing runs.
   - The modal or most recent passing run, or the run recorded at the last release.
   - Consensus across references was a null on my noise model. I'd re-test it on real variance
     before building it in.
3. **Diff workers:** stateless, CPU-bound, horizontally scaled.
   - The engine is pure, so the same `(ref, obs, params hash)` always gives the same result. Cache
     `DiffResult` under that key.
   - Banding plus Hirschberg for long runs; rayon inside a worker.
4. **Replay gate in CI:** a cassette store keyed by agent version.
   - The CI job pulls the cassette, replays, and posts the exit code and diverging exchange to
     the PR.
   - This is the measured-to-work path, so it's the core feature.
5. **Verify jobs:** sandboxed agent execution (containers), the live provider relay, rate
   limits, and a cost budget per verify. N re-runs × ddmin calls can get expensive, so memoize
   and cap the calls.
6. **UI:** reuse the `Document` contract (already versioned) and serve it from an API.

**Issues to raise yourself:**
- **Privacy:** bodies hold user data. Add redaction at ingest and tenant isolation. The local
  tool's answer ("never leaves your machine") no longer holds.
- **Determinism and versioning:** store the engine version and params hash with every result.
  Bump `schema_version` deliberately.
- **Non-determinism:** don't alert on every live-diff fork; 97% of passing pairs fork. Use
  replay, or a baseline of pass×pass divergence per task.
- **Cost:** quadratic alignment, so enforce limits per tenant.

---

## Drill 7 — Live-coding fallbacks (in case they ask you to code something related)

Practise writing these in Rust or Python in under 15 minutes each:
1. **Levenshtein / NW with linear gap.** Then extend it to affine gaps (three tables).
2. **The resync-k fork rule** over a `Vec<(kind, cost)>`: return `Option<usize>`.
3. **Ratcliff–Obershelp ratio** over token lists (iterative, with a work stack).
4. **ddmin** given an oracle `Fn(&[usize]) -> bool`.
5. **Canonicalize tool-call IDs** in a JSON value, preserving linkage (first-appearance tokens).
6. **Wilson interval** for k/n:
   `center = (p + z²/2n)/(1 + z²/n)`, `half = z·sqrt(p(1−p)/n + z²/4n²)/(1 + z²/n)`, z = 1.96.
   Check: 32/35 → [0.78, 0.97].

Reference skeleton for #2:
```rust
fn find_fork(moves: &[(bool /*is_sync*/, f64 /*cost*/)], tau: f64, k: usize) -> Option<usize> {
    let ok = |m: &(bool, f64)| m.0 && m.1 <= tau;
    let mut i = 0;
    while i < moves.len() {
        if ok(&moves[i]) { i += 1; continue; }
        let start = i;
        while i < moves.len() && !ok(&moves[i]) { i += 1; }
        let resynced = moves[i..].iter().take_while(|m| ok(m)).count();
        if resynced < k { return Some(start); }
    }
    None
}
```

---

## Drill 8 — The 5-minute screen-share demo (if they let you share)

```sh
amberfork demo                  # terminal fork, exit 1
echo $?                         # → 1  (diff(1)-style)
amberfork serve --demo          # browser view: grey sync, amber fork, field diff panel
amberfork diff bad.json --against good.json --json | jq '.fork, .attribution'
cargo run -q -p amberfork-bench -- report --results bench/results/chimera_noise_multiseed_test.json
```
Narrate:
1. "Same steps recede."
2. "The retry is absorbed."
3. "Here's the fork and its confidence."
4. "Here's the field that changed: the policy version."
5. "And the headline number re-renders offline from a committed file."

Check the demo works on your machine **the day before**. `serve` needs a release binary
(`cargo install amberfork`), because a git checkout has no web bundle.
