# amberfork — facts sheet (every number in one place)

### Q107. What are all the key numbers for amberfork?
**Tags:** facts, numbers, cheat sheet, statistics, settings
**Say it like this:** Use these exact figures. Each line is a separate fact.

**Project**
- Name: amberfork. Rust. Version 1.1.0. MIT licence. Published on crates.io. GitHub:
  Melvin0070/amberfork.
- 11 crates: amberfork-model, amberfork-ingest, amberfork-align, amberfork-layout,
  amberfork-server, amberfork-record, amberfork-replay, amberfork-attrib, amberfork-judge,
  amberfork (CLI), amberfork-bench. The web UI is a separate Leptos workspace.
- Size: about 41,700 raw lines of Rust, about 31,500 non-blank non-comment lines. The benchmark
  crate is about 16,000 lines.
- About 717 test functions, 14 snapshot files, 244 commits, about 97 notebook entries.
- 5 release targets: aarch64-apple-darwin, x86_64-apple-darwin, x86_64-unknown-linux-gnu,
  aarch64-unknown-linux-gnu, x86_64-pc-windows-msvc.
- Rust edition 2024, minimum Rust 1.88.
- Commands: diff, demo, serve, record, replay. Flags include --verify, --runs, --max-steps,
  --allow-unrelated, --json, --html, --judge.
- Timeline: first commit 2026-07-05; Python prototype 2026-07-07/08; v1.0.0 around early
  September 2026; v1.1.0 recorded 2026-11-25.

**Settings (frozen in bench/params.toml)**
- gap_open 0.6, gap_ext 0.3, tau 0.3, resync_k 2, max_steps 2000, verify runs 3.
- Text cap 600 characters per step. Comparison text = "name: outputs".

**Headline result (planted failures, locked test set)**
- 35 cases across 3 seeds (12 + 13 + 10).
- Within 3 steps: amberfork 0.91 (0.78–0.97); step-by-step 0.49 (0.33–0.64); names-only 0.20;
  random 0.29.
- Exact: amberfork 0.49; per seed 0.75 / 0.23 / 0.50; baselines at best 0.03.
- Within 1 step: amberfork 0.71.
- Practice set (25 cases): exact 0.56, within 1 0.72, within 3 1.00.
- Confidence calibration on test: 0.08 → 0.57 → 0.60 → 1.00 → 1.00.
- Identical at every reveal: v0.2.0, v0.4.0, v0.5.0, v1.0.0, v1.1.0.

**Prototype findings**
- Lining up 70% exact vs step-by-step 0% under noise; step-by-step 85% with no noise.
- First-difference rule 0.00 in all 9 settings.
- k=1: 0.05–0.07. k=2: 0.47–0.50. k=3: 0.28–0.42 (mean exact).
- Cost models: lexical 0.70, tf-idf 0.65, small embeddings 0.50, names-only 0.00 (seed 42).
- Fair embeddings test: BGE-small 0.53, lexical 0.50, tf-idf 0.53. A tie.

**Real-failure attempts**
- Cross-system pairs (n=4): 0.50 within 3 vs random 0.75.
- TRAIL↔HAL (n=23): amberfork 0.000 exact. Best AI judge 0.261. Random 0.174. 3 of 5 judge
  setups beat amberfork. After the fix: 0 of 9 vs random 1 of 9. Dataset retired.
- Perturbation (n=25): amberfork 1.00 exact, step-by-step also 1.00 (a tie).
- Terminal-Bench (685 practice / 2,670 test pairs):
  - Split flagged on pass-pass pairs: 96.7% / 97.5%.
  - AUROC: amberfork 0.614 / 0.593 vs length-only 0.614 / 0.605.
  - Lining up vs step-by-step: +0.045 / +0.025 (ranges exclude zero).

**Replay**
- Short agent: 0 of 30 false alarms, 30 of 30 changes caught; live diff split 2 of 50.
- Longer agent (35 recordings, 11–20 steps, median 18):
  - Replay false alarms 0/35. Live diff 56/70.
  - Replay caught 105/105 at the exact exchange.
  - Live diff on changed runs: 30/35 flagged, 0/35 within 3 steps of the change.
  - 54 of the 56 live false alarms were at the final answer.

**--verify ("prove it")**
- n=15. Recovered 13 (0.867, range 0.62–0.96). NotRecovered 2. Unverified 0.
- Agent: two steps (fruit, then colour). Model smollm2:135m, local Ollama, temperature 1.4.
- Split at step 1 in 10 cases, step 2 in 5. All votes unanimous.

**Speed (Apple M5, release build)**
- 100 steps: 90 ms, 11 MB. 500: 2.4 s, 24 MB. 1000: 8.3 s, 56 MB.
- 2000: 35 s, 152 MB. 5000: 4.6 min, 789 MB.
- Splitting text into words once instead of per cell: 1000 steps went from 12.18 s to 8.18 s.

**Other decisions**
- Consensus over 10 references: +0.016 (−0.024 to +0.056). No gain; feature dropped.
- No agent-level metric (it would measure something different from the published 53.5%).
- Published comparison numbers from Who&When: 53.5% agent-level, 14.2% step-level (by the
  dataset's authors, using LLMs).
