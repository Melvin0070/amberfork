# amberfork — interview knowledge base (all files combined)

Generated from kb/0*.md. One `### Q<n>.` heading per question; each has Tags, a spoken answer, key facts and follow-ups.

# amberfork interview knowledge base — index and glossary

## How this knowledge base is organised

- Every entry starts with `### Q<number>. <question>` and stands on its own: it repeats any fact
  it needs and never says "see above".
- Every entry has the same parts:
  - **Tags:** keywords for search.
  - **Say it like this:** the spoken answer, in plain words.
  - **Key facts:** exact numbers and names.
  - **Follow-ups:** the likely next questions, each with its own answer.
- Answers are written in first person, in the voice of the project's author.
- The project is called **amberfork** (spoken "amber-fork"). It is sometimes misspelled
  "Amberfolk". It is a Rust command-line tool, version 1.1.0, MIT licence, published on
  crates.io, source at github.com/Melvin0070/amberfork.

### Files
- `00-index-and-glossary.md`: this file. Plain-word definitions of every term.
- `01-project-and-pitch.md`: what the project is, pitches, the resume lines, motivation.
- `02-algorithm.md`: how runs are lined up, how steps are compared, the split rule, the settings.
- `03-evaluation.md`: how it was tested, every result (good and bad), statistics.
- `04-replay-and-verify.md`: record, replay, the "prove it" feature (`--verify`), delta debugging.
- `05-engineering.md`: Rust, architecture, testing, CI, releases, security, bugs.
- `06-behavioral-and-curveballs.md`: process, lessons, AI use, tough and odd questions.
- `07-facts-sheet.md`: every number in one place.
- `qa.jsonl`: every Q&A entry as one JSON object per line, generated from the files above.
- `ALL.md`: all files above joined into one document, for tools that take a single file.

---

## Glossary (plain words)

### Term: agent run (also: trajectory, trace, run)
One full attempt by an AI agent at a task, recorded as an ordered list of steps. Example steps:
"plan", "search the web", "read a page", "write the answer".

### Term: step
One action inside a run: a call to the language model, a tool call (search, read file), or
similar. In the code each step has a name, a kind (Llm, Tool, Agent, Other), inputs and outputs.

### Term: reference run / good run
The run that worked. In the code it is side "a", called the "model" side.

### Term: observed run / bad run
The run that failed, or the new run being checked. In the code it is side "b", called the "log"
side.

### Term: the fork / the split
The step where the bad run really goes a different way from the good run and never comes back.
"amberfork" is named after it: the fork is highlighted in amber.

### Term: alignment (lining up)
Matching the steps of two runs so that similar steps are paired, while allowing extra or missing
steps. Like matching two drafts of a document line by line, where one draft has an extra
paragraph.

### Term: positional comparison (step-by-step comparison, the simple way)
Comparing step 1 with step 1, step 2 with step 2, and so on. It breaks as soon as one run has an
extra step, because everything after that is shifted by one. This was the main baseline.

### Term: Needleman–Wunsch
A classic method from biology for lining up two DNA or protein sequences. It fills a table where
each cell holds the cheapest way to line up the first i items of one sequence with the first j
items of the other. Each cell comes from one of three moves: pair the two items, skip an item
in the first sequence, or skip an item in the second. The bottom-right cell is the best total,
and tracing back through the table gives the best matching. It's a "global" method, meaning it
lines up the whole of both sequences, start to end.

### Term: Smith–Waterman
The "local" version of sequence alignment: it finds the best-matching piece of the two
sequences and ignores the rest. Not used in amberfork, because the tool must account for every
step, especially the bad ending.

### Term: gap
A skipped step during alignment: a step that exists in one run but not the other. Example: a
retry that only happened in the bad run.

### Term: affine gap
A way of charging for gaps where starting a gap costs more (0.6) and making it longer costs less
(0.3 per extra step). So one long gap is cheaper than several short ones. This keeps a retry loop
together as one event. Comparison: a taxi with a starting fee plus a smaller per-kilometre
charge.

### Term: Gotoh algorithm
The standard way to do alignment with affine gaps. It keeps three tables instead of one: "ended
on a pair", "ended in a gap on side a", "ended in a gap on side b". It needs three because the
cost of the next skipped step depends on whether you are already inside a gap.

### Term: move (Sync, Log, Model)
One entry in the alignment result:
- **Sync**: a step from each run paired together.
- **Log move**: an extra step in the bad run (the good run has nothing there).
- **Model move**: a step the bad run skipped (only the good run has it).

The words "log move" and "model move" come from process mining (conformance checking).

### Term: cost / difference score
A number from 0 to 1 saying how different two steps are. 0 = identical, 1 = nothing in common.

### Term: lexical cost / word comparison
How amberfork scores two steps. Take the text "step name: step output", cut it at 600 characters,
split it into lowercase words, and measure how much of the word sequence overlaps. The overlap
measure is the Ratcliff–Obershelp ratio (also called the gestalt ratio). Difference score = 1 −
overlap. It is NOT tf-idf, and it is NOT embeddings.

### Term: Ratcliff–Obershelp ratio (gestalt ratio)
A text-similarity measure. Find the longest run of words the two texts share, then repeat on the
leftover parts to the left and right of it. Add up all the matched words (M). Ratio =
2 × M ÷ (total words in both texts). It's the same idea as Python's
`difflib.SequenceMatcher.ratio()`, applied to words instead of characters.

### Term: embeddings
Turning text into a list of numbers with an AI model so similar meanings have similar numbers.
Tested as a cost model (BGE-small): it tied with the word comparison, so it wasn't adopted.

### Term: tf-idf
A word-weighting method that gives rare words more weight. Tested only in the early Python
prototype; not used in the shipped tool.

### Term: tau (τ) = 0.3
The cutoff for "these two paired steps count as the same". Difference score ≤ 0.3 means same;
above 0.3 means different. Every value from 0.2 to 0.4 gave the same results, so 0.3 is the
middle of a safe range.

### Term: in sync
A pair of steps that the alignment matched AND whose difference score is ≤ 0.3.

### Term: resync / k = 2 (resync-k)
After a difference, the runs count as "back on track" only if the next 2 moves in a row are in
sync. k is that number. k=2 tested best (k=1 too lenient, k=3 too strict).

### Term: blip / benign divergence
A difference the runs recover from, like a retry or a reworded step. The tool ignores it.

### Term: fork rule (resync-k rule)
The split is the first block of differences that is NOT followed by k=2 in-sync moves. In plain
words: the first difference that never comes back. If every difference recovers, the runs
"converged" and there is no fork.

### Term: converged
The two runs had no real split. All differences were blips. In the code: `fork = None`, exit
code 0.

### Term: confidence (fork confidence)
How clearly the split step is different, rescaled to 0–1: (difference − 0.3) ÷ (1 − 0.3). Near 0
means a borderline call; 1 means completely different.

### Term: no common ground
Two runs where no step matches at all. The tool refuses to compare them (exit code 2) instead of
reporting a meaningless "split at step 0". The flag `--allow-unrelated` overrides.

### Term: chimera pair (planted failure)
A test case built by joining the start of one real agent log to the end of a different real log
at a known step, then adding harmless noise to the start (reworded steps, one duplicated retry).
The join point is the right answer. Used because the public dataset has no passing runs.

### Term: Who&When
A public research dataset of failing multi-agent runs, with the step that went wrong marked by
humans. It has no passing runs. Used as raw material for chimera pairs. Sourced from GitHub (MIT
licence).

### Term: TRAIL, HAL, GAIA
- **TRAIL**: a public dataset of agent traces with human-marked errors.
- **HAL**: a public leaderboard that publishes agent runs, including passing ones.
- **GAIA**: the question benchmark both use.

TRAIL failing runs were paired with HAL passing runs on the same GAIA question. That
real-failure test failed, and the dataset was retired.

### Term: Terminal-Bench
A public benchmark that publishes many runs of the same agent, model and task, some passing and
some failing. It produced the biggest finding: two passing runs already share only about a third
of their steps.

### Term: dev split / test split (practice set / locked test set)
The data was divided at the start by a hash of the run id: about 30% practice ("dev"), 70% test.
All tuning was done on dev. The test set is "sealed": scored once per release and never tuned
on.

### Term: pre-registration
Writing down, before running an experiment, what will be measured, what counts as success, and
what the conclusion will be either way. Committed to the repo's notebook first, so the goalposts
can't move later.

### Term: the notebook
`docs/notebook.md` in the repo: about 97 dated entries recording every experiment, decision,
result and mistake, including the failures.

### Term: Wilson interval
A way to put a 95% range around a success rate from a small sample. Example: 32 out of 35 gives
0.91 with a range of about 0.78 to 0.97.

### Term: paired bootstrap
A way to test whether method A beats method B when both ran on the same test cases. Resample the
cases many times and look at the range of the per-case difference. If the range excludes zero,
the difference is real.

### Term: AUROC
A score from 0.5 (no better than a coin) to 1.0 (perfect) for how well a number separates two
groups. Used on Terminal-Bench to check whether the tool can tell pass-vs-fail pairs from
pass-vs-pass pairs.

### Term: cassette (recording)
A JSON file made by `amberfork record`. It holds every request the agent sent to its model
provider and every answer it got back, in order. API keys are never saved.

### Term: record
The command that sits between the agent and its model provider on your own machine. It passes
everything through and saves it to a cassette.

### Term: replay
The command that runs your agent again but answers every model call from a cassette. The new run
stays identical to the recorded run until the agent sends a request the recording never saw.
Then it reports "diverged at exchange N" (exit code 1).

### Term: exchange
One request and its response inside a cassette.

### Term: live relay
During replay, sending a request that isn't on the recording to the real model provider. Used by
`replay --upstream` and by `--verify`.

### Term: --verify ("prove it" feature, counterfactual check)
Takes the bad recording, swaps in the good run's answer at the split step, and re-runs the agent
3 times. If the re-run now matches the good run, the split step is confirmed as the cause. The
result is one of three: Recovered, NotRecovered, Unverified (not sure).

### Term: counterfactual
"What would have happened if this one thing had been different?" `--verify` answers that by
actually re-running the agent.

### Term: delta debugging (ddmin)
A known method (Zeller and Hildebrandt) for finding the smallest set of changes that still causes
an effect. amberfork uses it to find the smallest set of swapped steps that still fixes the bad
run. It tries halves, then smaller pieces, until nothing more can be removed.

### Term: origination and propagation
After `--verify`:
- **origination**: the steps that actually caused the problem (the smallest fixing set).
- **propagation**: the steps that only went wrong because of the cause, and fix themselves once
  it is fixed.

### Term: static attribution
The default explanation without re-running anything: the cause is the split step, and every
later step is assumed to be a knock-on effect.

### Term: tool-call ID canonicalization
Agents' SDKs invent a fresh random ID for every tool call (like `call_abc123`). Replay replaces
these with numbered placeholders in order, so requests still match the recording, while keeping
track of which result belongs to which call.

### Term: DiffResult
The single result structure that every output (terminal, JSON, HTML, web page, benchmark) reads.
It has a version number, `schema_version`.

### Term: crate
A Rust package. amberfork has 11 crates.

### Term: exit code
The number a command returns when it finishes. amberfork follows the Unix diff convention:
0 = runs match, 1 = runs split, 2 = something went wrong.

---

# amberfork — the project, the pitch, the resume lines

### Q1. Tell me about this project. (short version)
**Tags:** pitch, intro, overview, elevator pitch
**Say it like this:**
"It's a debugging tool for AI agents, written in Rust. Say you have an agent run that failed, and
a similar one that worked. My tool lines the two runs up step by step and shows you where they
really went different. The tricky part is that agents are messy. They retry, they reword
things. So a simple side-by-side comparison falls apart, and I had to handle that."
**Key facts:** amberfork, Rust, v1.1.0, on crates.io, MIT licence, 11 crates.
**Follow-ups:**
- *"Go on" / "Tell me more."* → Use Q2.
- *"Why is a simple comparison not enough?"* → "If you compare step 1 with step 1, step 2 with
  step 2, one extra retry shifts everything after it by one. Then every later step looks
  different even if nothing really changed."
- *"Who is it for?"* → Use Q4.

### Q2. Tell me about this project. (longer version, about a minute)
**Tags:** pitch, overview, story, walkthrough
**Say it like this:**
"The problem was this. If you compare two agent runs step 1 with step 1, step 2 with step 2,
one extra retry early on throws everything off. After that, every step looks different.

So I borrowed an idea from biology. When scientists compare two DNA strands, they line them up
and allow gaps, so one extra letter doesn't ruin the whole comparison. I did the same with agent
steps. A retry becomes a small gap, and the runs line up again after it.

Then I needed a rule for where the real split is. My first idea, 'the first step that's
different', scored zero, because the first difference is almost always a harmless retry. So the
rule became: the split is the first difference that never comes back.

I tested it with a locked test set. It found the split within three steps 91% of the time,
against 49% for the simple approach. Then I tried real failures, and honestly it didn't work well
there. I published that too, and it changed the direction of the tool toward record and replay."
**Key facts:** 91% vs 49% within 3 steps; 35 locked test cases; first-difference rule scored 0.
**Follow-ups:**
- *"What changed the direction?"* → Use Q3.
- *"What's the biology idea called?"* → "Needleman–Wunsch, with affine gaps. It's the
  standard way to line up two DNA sequences."
- *"Why did it fail on real failures?"* → Use Q3 and file 03.

### Q3. What changed the direction of the project?
**Tags:** pivot, Terminal-Bench, replay, product change, null result
**Say it like this:**
"I tested on a big public set where the same agent did the same task many times. What I found
is that two runs that both *passed* already look really different from each other. They share
only about a third of their steps. So comparing two separate runs can't tell a real failure from
normal randomness. My tool flagged a split 97% of the time even when both runs were fine.

So I changed approach. You record one good run, and then you replay your agent against that
recording. Every time the agent asks the model something, the tool answers from the recording.
The new run stays identical until your change actually makes the agent do something different,
and then it tells you exactly where. That gave zero false alarms, against about 80% for
comparing two live runs."
**Key facts:**
- Terminal-Bench: 685 practice pairs, 2,670 test pairs.
- A split was flagged on 96.7% (practice) and 97.5% (test) of pairs where both runs passed.
- Replay false alarms: 0 of 35. Live-comparison false alarms: 56 of 70.
**Follow-ups:**
- *"Isn't replay just a cassette/VCR tool? That's not new."* → "Right, record and replay is
  an old idea, and I don't claim I invented it. What I added is measuring how much it matters
  for agents compared to diffing live runs, and building it into the same tool."
- *"So was the alignment wasted?"* → "No. When two runs share a start by construction, like a
  recording and its replay, or a before and after, you still want to see what changed, and
  lining up beats the simple comparison. On real runs it beat it by a small but real margin."

### Q4. Who would use this tool?
**Tags:** user, persona, use case, CI
**Say it like this:**
"Someone building an AI agent who changed something, like a prompt, a tool or a library, and
wants to know if the agent behaves differently, and where. The main use now is in automated tests
(CI): record a good run once, then replay every new change against it. The exit code tells the
test whether the run changed."
**Follow-ups:**
- *"Has anyone used it?"* → Answer honestly. If you don't know of real users: "It's published on
  crates.io and has a CI recipe in the docs. I don't have usage numbers. It's mainly been a
  serious project for me to build and measure properly."
- *"What would make teams adopt it?"* → "Running it in CI with zero setup, and reading the trace
  formats they already have. It reads Claude Code, Codex and OpenTelemetry files directly."

### Q5. What problem does it solve, in one sentence?
**Tags:** problem statement, motivation
**Say it like this:**
"When an AI agent run fails, it finds the step where it went different from a run that worked,
without getting fooled by harmless retries."

### Q6. Why did you build it?
**Tags:** motivation, why, inspiration
**Say it like this:**
"I kept seeing that debugging agents is mostly reading long logs side by side. Existing tools
store and show traces well, but comparing two runs was usually a step-by-step diff, and that
breaks with retries. The problem looked a lot like DNA alignment, which I knew is a solved
problem in a different field, so I wanted to see if that idea carries over, and measure it
honestly."
**Follow-ups:**
- *"Did it carry over?"* → "Partly. It clearly handles noise like retries better. But comparing
  two independent runs turned out to be too noisy to find real failures, which is why replay
  became the main feature."

### Q7. Why not just use LangSmith, Langfuse, Phoenix or another observability tool?
**Tags:** competitors, alternatives, LangSmith, Langfuse, differentiation
**Say it like this:**
"Those are good for storing and viewing traces, and some can compare runs. Mine is a small
command-line tool that runs fully on your machine, with no account and no API key, so it fits
easily into automated tests. What I focused on was the matching between two runs, plus measuring
how well that works, including where it doesn't. I wouldn't claim it replaces those tools. It
does one narrow job."
**Follow-ups:**
- *"What's your edge over them?"* → "Local, deterministic, measured. The alignment plus the split
  rule, and replay with measured false-alarm rates."

### Q8. Why is it called amberfork?
**Tags:** name, branding
**Say it like this:**
"The fork is the step where the runs split, and in the interface that step glows amber.
Everything that matches fades to grey, and the split stands out."

### Q9. Resume line 1: "Built and published a Rust debugger (11 crates, about 34k lines, 5 release targets) that aligns a failing AI-agent run against a good one using affine-gap Needleman-Wunsch, then pinpoints where they diverged." Explain it.
**Tags:** resume, line 1, crates, lines of code, release targets, Needleman-Wunsch
**Say it like this:**
"It's split into 11 Rust packages. The core logic is kept separate from anything that does
networking or files, so it's easy to test and always gives the same answer. You can install it
on Mac, Linux and Windows, five builds in total. And the core is a DNA-style alignment, with a
rule on top that finds where the runs split."
**Key facts:**
- 11 crates: model, ingest, align, layout, server, record, replay, attrib, judge, the CLI, bench.
  Plus a separate web UI project.
- Lines: about 42,000 lines of Rust including tests, about 31,000 without blank lines and
  comments. About 16,000 are the benchmark and testing tool.
- 5 targets: macOS (Apple chip and Intel), Linux (x86 and ARM), Windows (x86).
**Follow-ups:**
- *"34k lines, is that right?"* → "Roughly 40 thousand lines with tests, about 30 thousand of
  actual code. A big chunk, almost 40%, is the benchmark and testing setup." (Fix the resume
  number to match.)
- *"Why so many crates?"* → Use the file 05 question on crate count.
- *"What does 'release targets' mean?"* → "The platforms I ship ready-made programs for. Each one
  is built and tested on its own type of machine, so I know the program actually runs there."
- *"What's affine-gap Needleman–Wunsch?"* → Use file 02, Q on Needleman–Wunsch and affine gaps.

### Q10. Resume line 2: "Located injected failures within 3 steps 91% of the time vs 49% for the best baseline, on a pre-registered sealed test split (n=35), and published the natural-failure tests where the method lost." Explain it.
**Tags:** resume, line 2, 91%, baseline, sealed test, pre-registered, injected failures
**Say it like this:**
"To test it, I needed failures where I knew the right answer. So I took real agent logs, joined
the start of one to the end of another at a known point, and added harmless noise like retries
and reworded steps. Then I checked whether the tool found the join point.

I kept 35 test cases locked away, and wrote down my rules before running. On those, the tool
landed within three steps of the right answer 91% of the time. The simple step-by-step comparison
got 49%. Then I tested real failures, it lost there, and I published those results too."
**Key facts:**
- 32 of 35, Wilson range 0.78–0.97.
- Baseline 0.49 (0.33–0.64). The ranges don't overlap.
- Exact step: 0.49.
- 3 random seeds, with 12 + 13 + 10 test cases.
**Follow-ups:**
- *"Why within 3 steps, not exact?"* → "Exact was about 49% and swung a lot with the random noise,
  from 23% to 75% across seeds. So I committed to the stable 'within three' number before
  looking at the test set."
- *"Isn't planting the failure unfair?"* → "Partly. It mainly proves the tool tolerates noise.
  That's why I tested real failures next, and published that it didn't hold up."
- *"What's the baseline exactly?"* → "Step-by-step comparison using the same word-similarity
  score, so the only difference is lining up versus not lining up."
- *"What does pre-registered mean?"* → "I wrote down the measurement, what counts as success, and
  what I'd conclude, and committed it before running."
- *"What does sealed mean?"* → "The test cases were set aside at the start and only scored once
  per release, never used for tuning."

### Q11. Resume line 3: "Built replay verification that patches recorded runs and applies delta debugging to isolate the minimal cause, recovering 87% of real-provider runs (n=15) with no indeterminate result." Explain it.
**Tags:** resume, line 3, verify, delta debugging, 87%, counterfactual, real provider
**Say it like this:**
"This is the 'prove it' feature. Once the tool says 'the runs split here', you might ask if that's
really the cause. So it takes the bad run, swaps in what the good run got at that step, and runs
the agent again. If the agent now does the right thing, the cause is confirmed.

It re-runs three times and goes with the majority, because AI models are random. If the runs
disagree, it says 'not sure' instead of guessing. And if several steps were swapped, it narrows
them down to the smallest set that still fixes things. That narrowing method is delta debugging.

To be fair about the 87%: it was 15 runs of a small two-step agent on a tiny local model, with
the randomness turned up on purpose. 13 were confirmed and none came out 'not sure'."
**Key facts:**
- 13/15 Recovered (Wilson 0.62–0.96), 2 NotRecovered, 0 Unverified.
- Model smollm2:135m on local Ollama, temperature 1.4.
- 3 re-runs per check.
**Follow-ups:**
- *"What does 'real-provider' mean?"* → "A real language model answering over real HTTP, not a
  fake scripted stub. It was a small local model, not OpenAI."
- *"Why did 2 fail?"* → "The fix at step one was right, but step two was its own random draw, so
  the re-run still came out different. That's why the answer can be 'not sure' and isn't just
  yes or no."
- *"Is it useful on a real production agent?"* → "Not measured yet. It shows the whole chain
  works end to end on real model output."
- *"Why delta debugging for a two-step agent?"* → "On two steps it's trivial. It's there because
  real agents have longer chains and sometimes more than one cause. Plain halving would miss two
  causes."

### Q12. What's the one thing you're proudest of in this project?
**Tags:** proud, highlight, best part
**Say it like this:**
"Honestly, the testing setup. I built it so I couldn't fool myself: locked test cases, rules
written down first, failures published. It told me where my main idea didn't work, and that's
what pushed the tool toward replay, which does work."
**Follow-ups:**
- *"And technically?"* → "The split rule. Going from 'first difference', which scored zero, to
  'first difference that never comes back', which scored about 50% exact and 91% within three
  steps."

### Q13. What's the current status of the project?
**Tags:** status, version, maturity
**Say it like this:**
"It's at version 1.1. It has the compare command, record and replay, the 'prove it' check, a
browser view, and it reads Claude Code, Codex and OpenTelemetry traces directly. The ideas I
decided to postpone are written down as backlog issues."
**Key facts:** v1.1.0. Commands: diff, demo, serve, record, replay. ~97 notebook entries, 244
commits.

### Q14. How long did it take to build?
**Tags:** timeline, duration, effort
**Say it like this:**
"About five months. The first commits were in early July 2026. The Python prototype took a
couple of days. Version 1.0 came out around early September, and 1.1 in late November."
**Key facts:** first commit 2026-07-05. Prototype 2026-07-07/08. v1.1.0 recorded 2026-11-25.

### Q15. Explain the project to someone non-technical.
**Tags:** non-technical, simple explanation, analogy, PM
**Say it like this:**
"Imagine two recordings of an assistant doing the same job, and one of them went wrong. The tool
lines them up like two drafts of a document, ignores small stuff like 'tried twice', and
highlights the moment they really went separate ways. Then it can re-run the bad one with that
moment fixed, to check it was really the cause."

---

# amberfork — the algorithm (lining up, comparing steps, finding the split)

### Q16. How does the tool work, step by step?
**Tags:** pipeline, overview, how it works, architecture of the algorithm
**Say it like this:**
"Five steps.
1. Read both runs and turn them into one common format, a list of steps.
2. Give every pair of steps a difference score from 0 to 1.
3. Line the two runs up with a DNA-style alignment that allows extra or missing steps.
4. Walk along the lined-up result and find the first difference that never comes back. That's
   the split.
5. Show what exactly changed inside the matching steps, and how much time and tokens changed.

Optionally, it can then re-run the agent to prove the split is the cause."
**Key facts:** code in `crates/amberfork-align` (cost.rs, nw.rs, fork.rs, diff.rs).

### Q17. How does the tool line up two runs? What is Needleman–Wunsch?
**Tags:** Needleman-Wunsch, alignment, dynamic programming, DP table, DNA
**Say it like this:**
"It's a classic method from biology for lining up DNA. You build a table. Each cell answers: what's
the cheapest way to match the first few steps of run A with the first few steps of run B? At each
cell you have three choices: pair the two steps, which is cheap if they're similar; skip a step
in run A; or skip a step in run B. Skipping costs a bit. You fill the table from the top-left,
and the bottom-right cell is the cheapest total. Then you trace back through the table to read
off the actual matching."
**Key facts:** cost O(n × m) time and memory, where n and m are the two run lengths.
**Follow-ups:**
- *"Why is it called dynamic programming?"* → "Each cell is built from cells you already
  computed, so you solve small sub-problems once and reuse them."
- *"Can you write it on the board?"* → Use Q19.
- *"Why global and not local alignment?"* → Use Q21.

### Q18. What does "affine gap" mean, and why use it?
**Tags:** affine gap, gap penalty, gap open, gap extend, retry loop
**Say it like this:**
"When one run has extra steps, the tool has to skip them, and skipping costs something. Affine
means starting a skip costs more and continuing it costs less. In my settings the first skipped
step costs 0.6 and each extra one 0.3. A retry loop is one event, even if it's three steps long,
so this keeps it together as one block instead of breaking it into lots of little differences.
It's like a taxi fare: a starting fee, then a smaller charge per kilometre."
**Key facts:**
- gap_open = 0.6, gap_ext = 0.3.
- 3 skipped steps cost 0.6 + 0.3 + 0.3 = 1.2 (affine), not 1.8 (flat).
- The code rejects settings where extending costs more than opening.
**Follow-ups:**
- *"Did you test affine against a flat gap cost?"* → "No. I went with affine because it's the
  standard approach in biology, for the same reason. I spent my testing on the things I was less
  sure about, like the split rule. It would be an easy experiment to add."
- *"How did you pick 0.6 and 0.3?"* → "From a small grid in the early prototype, tuned on the
  practice set only, then frozen in a settings file whose fingerprint is printed with every
  result. I didn't do a full sweep afterwards."
- *"What goes wrong without it?"* → "A three-step detour could get matched in a scattered way, and
  the split rule would see several small problems instead of one."

### Q19. Write the recurrence for affine-gap alignment.
**Tags:** recurrence, Gotoh, three tables, whiteboard, formula
**Say it like this:**
"You keep three tables. S is 'ended by pairing two steps'. A is 'ended by skipping a step of
the good run'. B is 'ended by skipping a step of the bad run'. c(i,j) is the difference score of
the two steps."
```
S[i][j] = c(i,j) + min(S[i-1][j-1], A[i-1][j-1], B[i-1][j-1])
A[i][j] = min(S[i-1][j] + 0.6,  A[i-1][j] + 0.3)
B[i][j] = min(S[i][j-1] + 0.6,  B[i][j-1] + 0.3)
start: S[0][0] = 0, first row and column are gap runs, everything else infinity
answer: min of the three at the bottom-right cell
```
"You need three tables because the cost of the next skipped step depends on whether you're
already in a gap. That's the Gotoh algorithm."
**Follow-ups:**
- *"Why not one table?"* → "With one table you can't tell if the previous move was a gap, so you
  can't charge the cheaper 'extend' price."
- *"Can a gap on one side go straight into a gap on the other side?"* → "Not directly in my
  version; it has to pass through a pair first. That's a standard simplification."
- *"How do you trace back?"* → "I don't store arrows. At each cell I recompute which of the three
  options gave the minimum and step back that way. Ties prefer pairing, so a run compared with
  itself comes out as all pairs."

### Q20. Walk through a small alignment example.
**Tags:** worked example, toy example, retry, alignment example
**Say it like this:**
"Good run: plan, search, answer. Bad run: plan, retry, search, answer. Same name costs 0,
different name costs 1. The best alignment is: pair plan, skip retry, pair search, pair answer.
Total cost 0.6, just the one gap. The simple step-by-step comparison would pair search with
retry, and answer with search, then skip answer: a cost of 2.6, and it says everything after
step 2 is different."
**Key facts:** this exact case is a unit test (`extra_observed_step_is_a_log_move`).

### Q21. Why global alignment (Needleman–Wunsch) and not local (Smith–Waterman)?
**Tags:** global vs local, Smith-Waterman, design choice
**Say it like this:**
"Both runs try the same task from start to end, and I need every step accounted for. Local
alignment finds the best-matching piece and can ignore the rest, including the bad ending, which
is exactly what I'm looking for."

### Q22. Why not just compare step by step (positional diff)?
**Tags:** positional diff, baseline, why alignment, index comparison
**Say it like this:**
"Because one extra step shifts everything after it. Agents retry and reword all the time. In my
prototype tests, the step-by-step comparison scored 0% exact once harmless noise was added, but
85% without noise. So the whole value of lining up is handling that noise."
**Follow-ups:**
- *"So when is positional enough?"* → "When the runs can't change length before the important
  point. In one of my tests only the content changed, never the number of steps, and the simple
  comparison tied with mine. That's an honest result."

### Q23. How do you decide if two steps are the same? What's the difference score?
**Tags:** cost model, similarity, lexical, Ratcliff-Obershelp, gestalt, tokens
**Say it like this:**
"I take the step's name plus its output as text, cut at 600 characters, and split it into
lowercase words. Then I measure how much of the word sequence overlaps: find the longest shared
run of words, then repeat on the leftovers on each side, and add up the matches. The overlap is
2 × matched words over total words. The difference score is one minus that."
**Key facts:**
- Ratcliff–Obershelp (gestalt) ratio over word tokens. Text = "name: output", 600-character cap.
- Structured outputs are turned into JSON with sorted keys first, so the score never depends on
  key order.
**Follow-ups:**
- *"Give an example."* → "'search: census population 2020' vs 'search: census population
  figures': 3 of 4 words match, overlap 0.75, difference 0.25. That's under the 0.3 cutoff, so
  same step."
- *"Why outputs and not inputs?"* → "The input of a step is mostly the output of the step before.
  Including it counts the same change twice and blurs where the split is."
- *"Why cut at 600 characters?"* → "Huge tool outputs would dominate the score and slow
  everything down."
- *"Why words and not characters?"* → "Words scored equal or better on the practice set (0.75 vs
  0.70 exact), and it's about 36 times less work."
- *"Is it tf-idf?"* → "No. tf-idf was only in the early prototype. The shipped version is the word
  overlap ratio."

### Q24. Why didn't you use AI embeddings for similarity?
**Tags:** embeddings, BGE, semantic similarity, why not ML, tf-idf
**Say it like this:**
"I tried. In a fair test, an embedding model came out about the same as simple word comparison,
0.53 against 0.50 exact. That's a tie at that sample size. Since it wasn't better, I kept the
simple version. It's faster, needs no model download, and always gives the same answer. The code
is built so embeddings can plug in, but they'd have to beat the word comparison on the practice
set first."
**Key facts:**
- Fair test: BGE-small-en-v1.5 0.53, lexical 0.50, tf-idf 0.53.
- In the prototype, small static embeddings scored 0.50 vs lexical 0.70.
- On 4 cross-system pairs, embeddings were the only method reaching 100% within 3 steps, but
  with n=4 that's a hint, not a result.
**Follow-ups:**
- *"When would embeddings win?"* → "Probably when agents rephrase a lot with different words for
  the same thing, or across different systems. My tiny cross-system test hinted at that."
- *"Isn't simple word overlap naive?"* → "It's simple on purpose. It tied the fancier option, it's
  predictable, and it's explainable: you can see exactly which words matched."

### Q25. How do you decide where the runs split? What is the "never comes back" rule?
**Tags:** fork rule, resync-k, split rule, first difference, sustained divergence
**Say it like this:**
"My first idea was 'the first step that's different'. That scored zero, because the first
difference is almost always a harmless retry. So the rule became: walk through the lined-up runs,
and whenever there's a difference, check whether the next two steps match again. If they do, it
was just a blip, so skip it. The split is the first difference where they never get back in
sync. If every difference recovers, there's no split, and the runs converged."
**Key facts:**
- In the prototype, the first-difference rule scored 0.00 exact in all 9 test settings.
- Requiring 2 steps to recover scored about 0.47–0.50 exact.
**Follow-ups:**
- *"Give me an example."* → "The bad run searched twice, then matched again for two steps, so
  that's a blip. Later it read the wrong page, and after that nothing ever matched again. That's
  the split."
- *"Is this a known idea?"* → "Yes. Research on agent failures defines the decisive error as the
  one you never recover from. And DNA search tools have a similar idea, called X-drop: stop when
  the score drops and doesn't come back."
- *"Everyday analogy?"* → "Two people following a recipe. One drops a spoon and picks it up:
  that's a blip. The other adds salt instead of sugar: everything after that is different. That's
  the split."

### Q26. What does k = 2 mean, and why 2?
**Tags:** k, resync-k, k=2, recovery window, tuning
**Say it like this:**
"k is how many steps in a row have to match again after a difference before I trust that the runs
are back on track. I use 2. With 1, a single step can match by luck even after things went
wrong, so the real problem gets forgiven. With 3 it's too strict: a real retry doesn't always
get three clean steps before the next small blip, so the blip gets called the split. I tested
all three, and 2 was clearly best."
**Key facts:** mean exact on the practice set: k=1 0.05–0.07, k=2 0.47–0.50, k=3 0.28–0.42.
**Follow-ups:**
- *"Could k depend on run length?"* → "Possibly. That would be a fair experiment. I kept a single
  number because it worked across the noise levels I tested, and it's easy to explain."
- *"What happens with k=0?"* → "Every blip would count as recovered, so there could never be a
  split. The code rejects 0."

### Q27. What does tau = 0.3 mean, and why 0.3?
**Tags:** tau, threshold, cutoff, 0.3, in sync
**Say it like this:**
"Every pair of steps gets a difference score from 0 to 1. Tau is the cutoff. At 0.3 or below I
treat the steps as the same, maybe reworded a bit. Above that they're different. I picked 0.3
because anything from 0.2 to 0.4 gave the same results, so it's the middle of a safe range, not a
fine-tuned number."
**Key facts:** examples: difference 0.25 counts as the same; 0.33 counts as different (e.g.
"refund policy v3 30 days" vs "refund policy v1 14 days").
**Follow-ups:**
- *"Isn't a fixed cutoff fragile?"* → "It would be if results jumped around near it. They didn't:
  results were flat from 0.2 to 0.4."

### Q28. Is there a "substitution" move, where a step was replaced by a different one?
**Tags:** substitution, mismatch, move types
**Say it like this:**
"Not as a separate type. Two different steps can cost at most 1 to pair, while skipping both
would cost at least 1.2. So the alignment always prefers pairing them. A replaced step shows up as
a pair with a high difference score, and the 0.3 cutoff marks it as different."

### Q29. What are the move types in the output?
**Tags:** move types, sync, log move, model move
**Say it like this:**
"Three. A Sync is two steps paired. A Log move is an extra step only in the bad run. A Model move
is a step the bad run skipped. The names come from process mining, where you compare what a
system actually did against the expected process."

### Q30. How confident is the tool, and is the confidence meaningful?
**Tags:** confidence, calibration, reliability
**Say it like this:**
"It gives a confidence from 0 to 1 based on how clearly the split step is different. On my locked
test set it was meaningful: in the lowest-confidence group only 8% of answers were exactly right,
and in the top groups 100% were. But on one real-world dataset it gave a wrong answer at 0.97
confidence. So I treat it as a useful hint within similar data, not a guarantee."
**Key facts:**
- Formula: (difference − 0.3) ÷ 0.7, clamped to 0–1.
- Test calibration by bin: 0.08 → 0.57 → 0.60 → 1.00 → 1.00.

### Q31. What happens if the two runs have nothing in common?
**Tags:** no common ground, step 0 bug, unrelated runs, guard, exit code 2
**Say it like this:**
"That was a real bug I found. It used to say 'they split at step zero' with high confidence, 0.97
on one example, which isn't a finding, it's just two unrelated runs. Now, if no step matches at
all, it refuses and says 'no common ground', with exit code 2. You can force it with
`--allow-unrelated`."
**Follow-ups:**
- *"Did that fix change your main result?"* → "No. I checked: it never triggered on any of the 35
  locked test cases, and every number in the results table stayed exactly the same."
- *"Any downside?"* → "A run that goes wrong at its very first step and never recovers looks the
  same as two unrelated runs, so it gets refused too. Replay handles that case properly."
- *"Why a separate check instead of changing the result format?"* → "The result format was already
  published at version 1.0. Adding a field would have broken anyone using it, so I added a separate
  function instead."

### Q32. How fast is it? What's the time and memory cost?
**Tags:** complexity, performance, big-O, quadratic, scaling, memory
**Say it like this:**
"It compares every step with every other step, so time and memory grow with the square of the
length. A run of 500 steps takes about 2 seconds. 2,000 steps take about 35 seconds and about 150
megabytes. 5,000 steps take about four and a half minutes and almost 800 megabytes. I put a
default limit at 2,000 steps, so it says so up front instead of looking frozen."
**Key facts:**
- Measured on an Apple M5, release build: 100 steps 90 ms / 11 MB; 500 steps 2.4 s / 24 MB;
  1000 steps 8.3 s / 56 MB; 2000 steps 35 s / 152 MB; 5000 steps 4.6 min / 789 MB.
- Flag: `--max-steps`.
**Follow-ups:**
- *"Why is 2,000 steps so slow? That's only 4 million cells."* → "Each cell isn't one operation.
  It's a word-overlap comparison of two texts of up to 600 characters, which is its own little
  search. That's about two-thirds of the time. My first speed-up was splitting each step into
  words once up front instead of in every cell, which cut about a third (1000 steps went from 12
  to 8 seconds)."
- *"Where does the memory go?"* → "Four tables of numbers, each about steps × steps. At 2,000
  steps that's about 128 megabytes, close to the 152 I measured."
- *"What breaks first?"* → "Memory, before time."

### Q33. How would you make it scale to very long runs?
**Tags:** scaling, optimization, banding, Hirschberg, parallel, rayon
**Say it like this:**
"A few things. First, only compare steps that are near each other. Two runs of the same task stay
roughly in line until the split, so you only need a band around the diagonal of the table. Second,
there's a known trick, Hirschberg's algorithm, that cuts memory to almost nothing for about twice
the time, which fixes the real bottleneck. Third, make each cell cheaper: turn words into numbers
once, skip the expensive comparison when steps obviously differ, and compute cells in parallel,
since each one is independent."
**Follow-ups:**
- *"Risk of banding?"* → "A long detour can leave the band. You handle that by widening the band
  when the best path hits its edge."
- *"Would parallelism break determinism?"* → "No. Each cell's score doesn't depend on order, so
  you get the same answer."

### Q34. Agent runs can be trees (sub-agents, parallel tool calls). Why treat them as a list?
**Tags:** tree, DAG, sub-agents, parallel calls, limitation
**Say it like this:**
"Fair point. The data format keeps the parent links, but the alignment reads the steps as a list.
I kept it simple on purpose, because lining up lists is well understood and most traces I had
were basically lists. Tree matching is on the plan for the next version. The risk today is that
parallel calls finishing in a different order look like a difference."

### Q35. Does it matter which run is "good" and which is "bad"?
**Tags:** symmetry, direction, reference
**Say it like this:**
"The difference score is the same either way. But the meaning of the output depends on it: a Log
move means an extra step in the bad run, a Model move a step the bad run skipped, and the split is
reported in the bad run's step numbers."

### Q36. What else does the tool show besides the split step?
**Tags:** field diff, deltas, tokens, latency, output
**Say it like this:**
"For every pair of matched steps, it shows exactly which fields changed, like 'policy version went
from 3 to 1'. It also shows the change in total time and tokens, and at the split step. It doesn't
show dollar cost, because that needs a price table per model, which I decided was its own
problem."

### Q37. Why don't you use timing as a signal for matching?
**Tags:** timing, latency, design rule
**Say it like this:**
"Timing depends on the machine and the network, not on what the agent did. Using it would make
the same two runs match differently on a busy laptop. So timing is only shown, never used for
matching."

### Q38. Why don't you take pass/fail from the trace itself?
**Tags:** outcome, span status, design rule
**Say it like this:**
"Because a step can succeed technically, with an HTTP 200, while the run as a whole fails. So the
user says which run passed. The tool never guesses it from the trace."

### Q39. What is the multi-reference / consensus idea, and what happened?
**Tags:** consensus, multiple references, voting, null result
**Say it like this:**
"I thought comparing a bad run against ten good runs and voting would beat using one good run.
I wrote down the test first. Result: no gain. One noisy good run was already within 1.6 points of a
perfect one, so there was nothing left to win. I dropped the bigger feature I'd planned on top of
it. The caveat: that used my own noise, and real agent randomness might leave more room."
**Key facts:** n=25 practice cases. Difference +0.016 with range −0.024 to +0.056, which includes
zero.

---

# amberfork — testing, results, and statistics

### Q40. How did you test whether the tool works?
**Tags:** evaluation, benchmark, methodology, testing approach
**Say it like this:**
"In layers. First, planted failures in real agent logs, where I know the right answer. That
tests whether the tool handles noise like retries. Then four attempts at real failures, which
mostly didn't work. Then large real-world runs to check whether comparing two runs can tell a
failure from normal randomness. And then measurements of replay and the 'prove it' feature. All
of it under fixed rules: a locked test set, rules written down first, and every result
published, good or bad."
**Key facts:**
- Protocol in `BENCHMARK.md`.
- Every experiment is logged in `docs/notebook.md` (about 97 entries).
- Results are committed JSON files and re-render offline.

### Q41. What does "91%" mean exactly?
**Tags:** 91%, headline, result, within 3 steps
**Say it like this:**
"I had 35 test cases locked away. On 32 of them, the tool's answer was within three steps of the
right one. The simple step-by-step comparison got about half that, 49%."
**Key facts:**
- 0.91, Wilson range 0.78–0.97. Baseline 0.49 (0.33–0.64). Random 0.29.
- Exact step: 0.49 for the tool vs 0.03 at best for the baselines.
- Practice set (25 cases): 0.56 exact, 1.00 within 3.
**Follow-ups:**
- *"Why should I trust 35 cases?"* → Use Q46.
- *"Why within three?"* → Use Q43.

### Q42. How did you get test cases where you know the right answer? (chimera pairs)
**Tags:** chimera, planted failure, injected fork, test data, Who&When
**Say it like this:**
"The public dataset, Who&When, only has failed runs, with no passing ones to compare against. So
I made my own pairs. I took a real agent log as the good run. For the bad run, I kept the start
of that log and joined on the ending of a *different* real log at a random step. That step is the
right answer. Then I added harmless noise to the start: about 40% of steps slightly reworded
by dropping some words, plus one duplicated 'retry' step. The question is whether the tool still
finds the join."
**Key facts:**
- Rewording: 40% of steps, 12% of words dropped.
- One retry inserted.
- Runs of 12–60 steps.
- Seeds 42, 43, 44.
**Follow-ups:**
- *"Why add noise?"* → "Without noise, the simple step-by-step method already gets 85% exact. The
  noise is what real agents do, and it's what breaks the simple method."
- *"Why real logs and not made-up ones?"* → "So the content, length and wording are realistic.
  Only the join point is artificial."

### Q43. Why report "within 3 steps" instead of exact?
**Tags:** window, exact match, seed sensitivity, ±3
**Say it like this:**
"Exact was about 49%, and it swung a lot with the random noise: 75%, 23% and 50% across the three
random seeds. I saw that swing on the practice set first. In fact my first README led with the
lucky 75%, and I caught it and corrected it. So I committed to the stable 'within three steps'
number before revealing the test set. Also, 'where they first really split' and 'where the
mistake is' can honestly be a step apart."

### Q44. Isn't the planted-failure test rigged in your favour?
**Tags:** circular, bias, criticism, injected, validity
**Say it like this:**
"A little, yes, and I say so in the writeup. The joined ending really is different from the join
point on, which suits a content-based method. So it mostly proves the tool handles noise like
retries. The fair part is the comparison: the simple method got the same cases and the same word
comparison, and it lost because of the retries. That's exactly why I then tested real failures."

### Q45. What do "pre-registered" and "sealed test set" mean in practice?
**Tags:** pre-registration, sealed, locked test set, dev/test split, methodology
**Say it like this:**
"At the start I split the data into a practice set and a test set, using a hash of each run's
ID, about 30/70. I tuned everything on the practice set only. The test set is scored once per
release and never used for tuning. Before each experiment, I wrote down what I'd measure, what
would count as success, and what I'd conclude either way, and committed it. The settings file's
fingerprint (a sha256 hash) is printed with every result, so you can tell exactly which settings
produced it."
**Follow-ups:**
- *"Did the test score change between releases?"* → "No. It was re-scored at five releases (0.2,
  0.4, 0.5, 1.0 and 1.1) and came out identical every time."
- *"What if a test result made you want to change something?"* → "Then I'd tune on the practice
  set and report the new test number next to the old one, never replacing it."
- *"Did you ever break your own rules?"* → "Once, on timing: at version 1.0 I ran the test reveal
  after tagging the release instead of before. No number changed, but I logged it as a mistake and
  did it in the right order at 1.1."

### Q46. 35 test cases is tiny. Why should anyone trust it?
**Tags:** sample size, small n, confidence interval, statistics
**Say it like this:**
"You're right, it's small. That's why I always give a range, not just the number: roughly 78 to
97% for my tool, against 33 to 64% for the simple one. The ranges don't overlap, so the gap is
real. But I wouldn't defend '91' to the decimal. When the sample was really too small, like 4
cases in one test, I published it as a hint, not a result."
**Follow-ups:**
- *"What's a Wilson interval?"* → "A standard way to put a 95% range on a success rate from a small
  sample. It behaves better than the textbook formula near 0% or 100%."
- *"How do you compare two methods on the same cases?"* → "With a paired bootstrap. Resample the
  cases many times and look at the range of the difference per case. If it excludes zero, the
  difference is real. That's stronger than checking whether two ranges overlap."

### Q47. What were the baselines?
**Tags:** baselines, comparison, random, positional, structural, LLM judge
**Say it like this:**
"Four kinds. A random guess. The simple step-by-step comparison with the same word scoring. A
version that lines up but only looks at step names and types, not content. And on the real-world
data, asking AI models like GPT to find the step. All of them ran on exactly the same cases."
**Key facts:**
- Test exact / within 3: random 0.00 / 0.29; step-by-step 0.00 / 0.49; names-only 0.03 / 0.20;
  amberfork 0.49 / 0.91.
**Follow-ups:**
- *"Why the names-only version?"* → "To separate two questions: what does lining up add, and what
  does looking at the content add? Names-only did badly, so content carries most of the signal."

### Q48. Tell me about a result that went against you.
**Tags:** failure, negative result, TRAIL, HAL, LLM judge, honesty
**Say it like this:**
"The best example: I tested on real failures where humans had marked the step that went wrong. I
paired failing runs from one dataset, TRAIL, with passing runs from another, HAL, on the same
question. I also tested just asking AI models like GPT to find the step, and set that test up
fairly before writing any of it. The AI models did better. My tool got zero exact matches.

When I dug in, the two runs in each pair didn't share a single step name, because they came from
different systems. So my tool had nothing to line up, and kept answering 'step zero'. I tried a
fix, and I'd decided beforehand that if the fix didn't help, I'd retire that dataset. It didn't
help, 0 out of 9 against 1 out of 9 for random, so I retired it and published it as a failed
experiment."
**Key facts:**
- 23 practice pairs. amberfork 0.000 exact. Best AI model 0.261 exact. Random 0.174.
- 3 of 5 AI-model setups beat amberfork with ranges excluding zero.
- No method beat random within 3 steps.
**Follow-ups:**
- *"So should people just ask GPT?"* → "On that dataset it did better, but nothing beat random
  within three steps, so the dataset barely tells any method apart. And interestingly, giving the
  AI both runs did worse than giving it only the failed one. The good run seemed to distract it."
- *"Why not keep tweaking until it works?"* → "Because that's how you fool yourself. I set a stop
  rule in advance and followed it."

### Q49. What were all four attempts at real failures?
**Tags:** natural failures, real-world tests, Mode A prime, perturbation, Terminal-Bench, TRAIL
**Say it like this:**
"Four attempts.
- **Cross-system pairs from public data:** only 4 pairs existed. It did worse than random, but
  4 is too few to mean much.
- **TRAIL against HAL:** AI models beat it.
- **My own local agent with one tool's answer swapped:** it got everything right, but so did the
  simple method, because the swap never changed the number of steps.
- **Terminal-Bench:** the big one. Comparing two separate runs couldn't tell failures from
  normal randomness."
**Key facts:**
- Cross-system (n=4): 0.50 within 3 vs random 0.75.
- TRAIL↔HAL (n=23): 0.000 exact.
- Perturbation (n=25): 1.00 exact, tied by step-by-step at 1.00.
- Terminal-Bench (685 practice, 2,670 test): no better than run length.

### Q50. What's the Terminal-Bench result and why does it matter?
**Tags:** Terminal-Bench, AUROC, null result, key finding, run length
**Say it like this:**
"Terminal-Bench publishes many runs of the same agent on the same task, some passing and some
failing, so I could build real pairs. There's no marked failure step, so the question was simpler:
can my tool tell a pass-vs-fail pair from a pass-vs-pass pair? It couldn't do better than a score
that only looks at the two runs' lengths. And it flagged a split on about 97% of pairs where both
runs passed. Two passing runs share only about a third of their steps. So comparing two separate
live runs can't find failures, and that's what moved the tool to record and replay."
**Key facts:**
- Practice (685 pairs): tool 0.614 vs length-only 0.614.
- Test (2,670 pairs): tool 0.593 vs length-only 0.605.
- Split flagged on pass-pass pairs: 96.7% practice, 97.5% test.
**Follow-ups:**
- *"Was there any positive result?"* → "Yes, one. Lining up beat the simple step-by-step method on
  these real runs: +0.045 on practice, +0.025 on test, both ranges excluding zero. That was the
  first win without planted noise."
- *"Could something else explain the null?"* → "Two things I didn't test: tool outputs were cut at
  5,000 characters, and my score only compares outputs, so most tool calls match by name alone. It
  is also only one dataset."
- *"What's AUROC?"* → "A score from 0.5 (coin flip) to 1 (perfect) for how well a number separates
  two groups."

### Q51. What's the perturbation test, and what did you learn from the tie?
**Tags:** perturbation, tie, harness design, local agent, qwen
**Say it like this:**
"I ran a real local agent and swapped one tool's answer for a wrong one, like a stale document.
My tool got all 25 right, but so did the simple method. The swap changed what a tool returned but
never how many steps happened, so the runs stayed perfectly in line and the simple method couldn't
lose. Lesson: lining up only helps when the runs can differ in length or order before the
important point. My test design couldn't show that."
**Key facts:** local model qwen3:8b; 25 cases; both methods 1.00 exact.

### Q52. What would you do to get a real-world accuracy number?
**Tags:** future evaluation, next steps, better benchmark
**Say it like this:**
"Build pairs where the two runs share the same start and environment by design, then make a
realistic change, like a stale tool result or a changed prompt, and let the agent run live so the
number of steps can change, not just the content. My perturbation test only changed content.
Ideally also a dataset of repeated runs with the failing step marked by people."

### Q53. Do you compare against LLM-as-judge?
**Tags:** LLM judge, GPT, Gemini, baseline, AI comparison
**Say it like this:**
"Yes, on the real-failure dataset, and it beat my tool there. I set it up fairly: the same cases,
answers cached so the table can be re-run offline, and a version that sees both runs so it had the
same information as my tool. On the planted-failure test I didn't run AI judges, because the
cleaned-up test files would give an AI an unfair clue at the join point."
**Key facts:**
- Models: gpt-5.6-sol, gpt-5.6-luna, gemini-3.6-flash, qwen3:8b (local).
- Best: single-run judge 0.261 exact.

### Q54. How do you make sure the numbers are reproducible?
**Tags:** reproducibility, determinism, byte-identical, CI gate
**Say it like this:**
"The core has no randomness, no network and no clock, so the same input always gives the same
output. The settings live in a file whose exact bytes are fingerprinted. Results are saved files,
and the headline table is rebuilt from them in CI and compared byte for byte. A test re-runs the
practice benchmark on every build, so if a code change moves the score, the build fails. AI judge
answers are cached, so those tables also replay offline."

### Q55. Why didn't you report "which agent made the mistake", like the published benchmark does?
**Tags:** agent-level accuracy, Who&When metric, decision
**Say it like this:**
"The only cheap way to get it from my output would measure something different from what the
published number measures. In the data, the agent marked as responsible isn't always the agent
at the marked step. So it would look comparable but wouldn't be. I decided not to report it and
wrote down why."

### Q56. What were your biggest measurement mistakes?
**Tags:** mistakes, lessons, self-correction
**Say it like this:**
"Three. First, my early headline came from a lucky random seed, 75% exact. The other seeds gave
29% and 60%. I corrected it publicly. Second, at version 1.0 I ran the locked test after tagging
the release, not before. Third, an audit found I had quietly dropped the AI-judge comparison from
the plan, so I put it back, and it ended up beating me."
**Follow-ups:**
- *"Anything else?"* → "One recording session ran with the model server down and logged 105
  failed attempts in under a minute. I kept that log, marked it void, and fixed the recorder to
  check the server first."

---

# amberfork — record, replay, and the "prove it" feature (--verify)

### Q57. How does recording work?
**Tags:** record, proxy, cassette, how record works
**Say it like this:**
"Normally your agent talks directly to OpenAI or whichever provider. When you record, my tool
starts a small proxy on your own machine and launches your agent with its base-URL setting
pointed at the proxy. The proxy passes every request on to the real provider and saves each
request and answer to a file, a cassette. When the agent finishes, the tool exits with the
agent's own exit code, so your scripts behave the same as before."
**Key facts:**
- Command: `amberfork record --upstream https://api.openai.com --base-url-env OPENAI_BASE_URL --out good.cassette.json -- python agent.py`.
- The proxy only listens on 127.0.0.1.
**Follow-ups:**
- *"Does it need changes to the agent's code?"* → "No. It only changes the environment variable
  that tells the SDK where the API is. Almost every SDK supports that."
- *"What about streaming responses?"* → "It waits for the whole response and saves it in one
  piece. The content is right, but the timing of the stream isn't kept."

### Q58. Is the API key saved in the recording? What about privacy?
**Tags:** privacy, security, API key, redaction, headers
**Say it like this:**
"The key is never saved. The recording keeps only a short approved list of headers: content-type
and accept on requests, content-type on responses. It's an approved list rather than a blocked
list on purpose. With a blocked list, the next provider's new key header would leak. The message
content itself is saved as-is, and the tool prints a warning about that. Hiding content
automatically is planned but not built, because it's tricky to do without breaking replay."

### Q59. How does replay work?
**Tags:** replay, how replay works, offline, CI gate
**Say it like this:**
"You run your agent again, but pointed at my tool instead of the real provider. Every time the
agent asks the model something, the tool looks for the same request in the recording and answers
with the saved response. No network, no key. The run stays identical to the recording until your
change makes the agent ask something the recording never saw. Then the tool stops and says
'diverged at exchange N', with exit code 1. If everything matched, exit code 0."
**Key facts:** exit 0 = followed the recording; 1 = diverged (or the agent stopped early); 2 =
something went wrong.
**Follow-ups:**
- *"How is that different from diffing two live runs?"* → "Two live runs drift apart on their own,
  because the model is random. Replay removes that randomness by answering from the recording.
  So any difference has to come from your change."

### Q60. How does replay decide if a request "matches" the recording?
**Tags:** request matching, canonicalization, replay matching
**Say it like this:**
"It compares the method, the URL path and the request body. Headers are ignored, since they
hold the key and other noise. JSON bodies are compared by content, so different key order still
matches. The one special case is tool-call IDs."
**Follow-ups:**
- *"What about the tool-call IDs?"* → Use Q61.
- *"What about timestamps in prompts?"* → "Not handled. If your prompt includes the current time,
  it diverges at the first request. That's documented. Agents need reproducible requests for
  replay."

### Q61. Agents create random IDs on every run. How does replay still match?
**Tags:** tool call ID, random IDs, canonicalization, call_id
**Say it like this:**
"That was the main practical problem. SDKs give every tool call a fresh random ID, like
`call_abc123`, and those IDs appear in the next request. So after the first tool call nothing
would match. I replace those IDs with simple numbered placeholders in order of appearance, so the
matching works and it still knows which result belongs to which call. I kept it narrow: an `id`
field is only replaced inside a tool-call object. A real ID inside your data still counts as a
real difference."

### Q62. What if the agent sends the exact same request twice?
**Tags:** duplicate requests, retries, polling, limitation
**Say it like this:**
"Right now replay gives back the first saved answer both times, because it searches from the top
and doesn't mark answers as used. If the agent was retrying after an error and expected a
different answer the second time, that's a gap. The fix is to hand out saved answers in order,
one per matching request."

### Q63. Can replay test a new model version?
**Tags:** model upgrade, limitation, what replay doesn't test
**Say it like this:**
"No. The answers come from the recording, so if you only swap the model and keep the prompts the
same, every request matches and you just get the old model's answers back. Replay tests your own
code's behaviour given the same model answers. To test a model change, you need live runs, and
then you're back to the randomness problem."

### Q64. How well does replay work? What did you measure?
**Tags:** replay results, false alarms, 0 of 35, 105 of 105
**Say it like this:**
"I recorded a tool-using agent on a local model, 35 recordings of 11 to 20 steps each. With the
agent unchanged, replay raised zero false alarms out of 35, while comparing two live runs raised 56
false alarms out of 70. When I changed one lookup result, replay caught all 105 changes at exactly
the right step."
**Key facts:**
- Replay false alarms: 0/35 (range 0–10%). Live diff: 56/70 (69–88%).
- Changes caught at the exact exchange: 105/105.
- Live diff on changed runs: flagged 30/35, but 0/35 within 3 steps of the change.
- 54 of the 56 live false alarms were at the final step: the model wording its final answer
  differently.
**Follow-ups:**
- *"Isn't catching 105 of 105 obvious with exact matching?"* → "Yes. The value is that 140
  replays ran through the real shipped tool on real model output without bugs, and that the live
  comparison shows why you'd want replay. Naming the first changed request isn't the same as
  explaining the cause."
- *"Is 80% false alarms typical for live diffs?"* → "No, it's one agent. Most of those alarms were
  just the final answer worded differently. On a shorter scripted agent, live diffs only flagged
  4%."

### Q65. What is the "prove it" feature (--verify)? Walk me through it.
**Tags:** verify, counterfactual, prove it, patch, re-run
**Say it like this:**
"Once the tool says 'the runs split at this step', it can check whether that step is really the
cause. It takes the bad recording and swaps in the answer the good run got at that step. Then it
re-runs the agent against that patched recording. Before the split everything is replayed. After
the swap the agent's requests change, so those go to the real model live. Then I compare the new
run with the good run using the same matching. If they now match, the swap fixed it, so that step
was the cause. I do this three times and take the majority, because the model is random. If it's
a tie, it says 'not sure' instead of guessing."
**Key facts:**
- Three possible answers: Recovered, NotRecovered, Unverified.
- `--runs` defaults to 3.
- Both inputs must be recordings (cassettes).
**Follow-ups:**
- *"Why swap the answer and not the request?"* → "The idea is 'what if the world had told the
  agent the right thing at that step?'. You change what the agent received and watch what it does
  next."
- *"Why swap the whole answer, not just one field?"* → "Each recorded step is one whole response,
  so that's the smallest piece I can honestly swap. Narrowing it further is what delta debugging
  is for."
- *"What if the split step is an extra step that only one run has?"* → "Then there's no good answer
  to swap in, so it can't be checked, and it says so instead of guessing."
- *"How do you define 'fixed'?"* → "Exactly the same way the tool defines 'no split' everywhere
  else. There's no second definition that could disagree."

### Q66. What is delta debugging and why use it?
**Tags:** delta debugging, ddmin, minimization, Zeller
**Say it like this:**
"Sometimes more than one step needs fixing. Delta debugging is a known method, from Andreas
Zeller, for finding the smallest set of changes that still causes an effect. Here the effect is
'the run is fixed'. You start with all the steps after the split swapped. Then you try only half,
then the other half, then smaller pieces, keeping whatever still fixes the run, until you can't
remove any single step. What's left is the cause. The rest only went wrong because of it."
**Key facts:**
- One cause takes a few tries that grow slowly with length. A test checks it's at most
  3 × log₂(n).
- Two separate causes take more tries.
- The result splits steps into origination (the cause) and propagation (the knock-on effects).
**Follow-ups:**
- *"Why not just binary search?"* → Use Q67.
- *"Isn't it expensive?"* → "Each try means three agent re-runs. With one cause it's a handful of
  tries. One thing I'd improve: it doesn't remember sets it already tried, so with two causes it
  repeats some tries."

### Q67. Why delta debugging instead of plain binary search?
**Tags:** binary search, bisection, multiple causes
**Say it like this:**
"Binary search assumes exactly one cause. If two separate steps both need fixing, neither half
fixes the run on its own, and binary search gets stuck. Delta debugging then tries smaller pieces
and leaving pieces out, so it still finds both. With a single cause it's nearly as fast."
**Key facts:**
- Example with 6 steps and cause {2}: 6 tries.
- Example with causes {1, 4}: about 26 tries, and it still finds both.

### Q68. The model is random. Doesn't that break the narrowing?
**Tags:** non-determinism, randomness, oracle, inconclusive
**Say it like this:**
"It could, so I protected against it. A 'not sure' result never counts as 'fixed'. So randomness
can only stop the narrowing early. It can't make it point at the wrong steps. And before narrowing,
it checks that swapping everything actually fixes the run. If it doesn't, it reports that instead
of inventing a cause."

### Q69. What does the 87% result really show?
**Tags:** 87%, verify result, limitations, honest
**Say it like this:**
"That the whole chain works end to end with a real model: swap, live re-run, compare, vote,
narrow down. It was a small two-step agent on a tiny local model, with randomness turned up on
purpose so that the good and bad runs really differ. 13 of 15 were confirmed, and none came out
'not sure'. It doesn't prove anything about big production agents, and I didn't have data where
the true cause was known in advance."
**Key facts:**
- Agent: step 1 names a fruit; step 2 includes that fruit in its prompt and names a colour.
- Model smollm2:135m via local Ollama, temperature 1.4.
- Split at step 1 in 10 cases, at step 2 in 5.
- All 15 votes were unanimous.
**Follow-ups:**
- *"Why did 2 fail?"* → "In both, the fix at the first step was right. But the second step is its
  own random draw at high temperature, so the re-run picked a different colour anyway. Two sources
  of randomness. That's exactly why the answer can be 'not sure' and isn't forced to yes or no."
- *"Why not test on the dataset where you knew the cause?"* → "In that dataset the fault was in the
  agent's own local code, not in a model response, so swapping a response can't reach it. I wrote
  that down as a real gap."

### Q70. Does --verify work with OpenAI or other paid providers?
**Tags:** OpenAI, API key, bug, live relay, authentication
**Say it like this:**
"It was only measured with a local model. While preparing for interviews I found a bug: when
replay forwarded a request to the real provider, it was dropping the API key header. The local
model doesn't need a key, so nobody had noticed. I wrote a test that proved it, then fixed it so
the key goes to the provider but still never gets saved to the recording file."
**Key facts:**
- The cause: the replay server applied the 'safe headers only' filter before forwarding instead
  of only when saving.
- The fix: forward all headers except connection-specific ones; filter only when writing the
  recording.
- Two new tests.

### Q71. What known limitations does record/replay have?
**Tags:** limitations, weaknesses, known issues, replay gaps
**Say it like this:**
"A few, and I'd rather name them myself:
- the same request twice gets the same saved answer;
- timestamps or random values in prompts break matching immediately;
- streaming is saved in one piece;
- it doesn't test model changes;
- message content is saved unredacted;
- recording passes the agent's 'accept compressed' header through, so some SDKs may produce
  compressed bytes in the saved file. I spotted that one and haven't fixed it yet."

### Q72. Why did record/replay become the main feature?
**Tags:** pivot, product direction, why replay
**Say it like this:**
"Because the measurements said so. Comparing two separate live runs flagged a split almost every
time, even when both runs passed. Replay makes the second run the same as the first until your
change matters, so a flag actually means something. It even came out of the testing process
itself: while reviewing my CI docs, I noticed they described a replay command that didn't exist
yet."

---

# amberfork — engineering, architecture, Rust, testing, releases

### Q73. Why Rust?
**Tags:** Rust, language choice, why Rust
**Say it like this:**
"I wanted a single program that's easy to install on any machine, which matters for a tool that
runs in CI. The core algorithm is heavy, so speed matters. And Rust's type system helped me make
mistakes hard to write. For example, a matched pair of steps can only be created through a
function that guarantees both sides exist. The downside is that it's slower to experiment in, so
I did the first prototype in Python and only moved to Rust once the idea worked."
**Follow-ups:**
- *"What was hard in Rust?"* → "The async parts: the proxy, the replay server, and re-running the
  agent several times with a random model. I kept async out of the core completely, which made
  everything else simpler."

### Q74. Describe the architecture.
**Tags:** architecture, crates, design, modules
**Say it like this:**
"There are 11 packages. In the middle is a data model: a run is a list of steps, and there's one
result format. Around it:
- an input package that reads all the trace formats;
- the core alignment package;
- a layout package that turns results into something to display;
- record, replay, and the 'prove it' package;
- a web server for the browser view;
- a small optional AI-narration package;
- the command-line program;
- the benchmark package.

The main rule is that the core logic does no networking, no file access and no async. All of that
lives at the edges."
**Key facts:**
- Crates: amberfork-model, -ingest, -align, -layout, -server, -record, -replay, -attrib, -judge,
  amberfork (CLI), -bench.
- The web UI is a separate Leptos project.

### Q75. Why keep the core free of networking and async?
**Tags:** pure core, sync, async edges, determinism, design principle
**Say it like this:**
"Three reasons. It always gives the same answer, which the benchmark depends on. It's easy to test,
with no fake servers or clocks. And it can be reused. The browser view compiles the layout package
to WebAssembly, which only works because it doesn't pull in any networking."

### Q76. Why 11 packages? Isn't that over-engineered?
**Tags:** crate count, over-engineering, modularity
**Say it like this:**
"I planned 14 at first and cut it down. Early versions had only five, and I added packages only
when a feature needed one. The ones I didn't need yet, like storage and clustering, I never built.
The risk I've noted is that the core package gets too big, and the natural time to split it is
when a second scoring method arrives."

### Q77. What's the result format, and why does it have a version number?
**Tags:** DiffResult, schema version, contract, API stability
**Say it like this:**
"There's one result structure that everything reads: the terminal output, JSON output, the HTML
export, the browser view and the benchmark. It has a version number. The rule is never to make a
special copy for one consumer, and to bump the version on purpose when it changes. That keeps five
different outputs from drifting apart."

### Q78. How did you test the code?
**Tags:** testing, unit tests, property tests, snapshot tests, TDD
**Say it like this:**
"Tests first, one small feature at a time. About 700 tests:
- checks on the algorithm's rules, like every step appears exactly once and in order;
- a test that throws random runs at it and checks that a run compared with itself always fully
  matches;
- snapshot tests for the screen output;
- tests with real local network connections for the proxy and servers;
- full command-line tests that check exit codes.

Tests that need the internet are switched off by default, so CI runs offline."
**Key facts:** about 717 test functions, 14 snapshot files, proptest for the self-match rule.

### Q79. What runs in CI?
**Tags:** CI, GitHub Actions, clippy, cargo deny, MSRV
**Say it like this:**
"Formatting checks, the strict linter with warnings treated as errors, all tests, a check that it
builds on the oldest Rust version I support, a licence and security-advisory check on
dependencies, a separate job for the web view, and a job that runs the examples from my CI docs
for real. Inside the normal tests there's also a benchmark check: if a code change moves the
practice score, the build fails."
**Key facts:** minimum Rust version 1.88; tools: cargo fmt, clippy -D warnings, cargo-deny.

### Q80. How do releases work? What are the 5 release targets?
**Tags:** release, cross-platform, targets, crates.io, GitHub releases
**Say it like this:**
"Pushing a version tag triggers the release workflow. It builds for five platforms: Mac with
Apple chips and Intel, Linux on x86 and ARM, and Windows. Each one is built on its own machine type,
so a quick smoke test actually runs the program. It also builds the web view and bundles it inside
the program. Then it makes a GitHub release with checksums. Publishing to crates.io I do by hand
from Linux."
**Follow-ups:**
- *"Any release problems?"* → "One version couldn't be published because a file reference
  pointed outside the package, so I skipped it and released the fixed one. Another time a CI
  machine type silently queued for about 20 hours."

### Q81. What are the exit codes and why?
**Tags:** exit codes, Unix convention, CI integration
**Say it like this:**
"It follows the Unix `diff` convention: 0 means the runs match, 1 means they split, 2 means
something went wrong. That way it drops into any CI script without extra flags. I deliberately
didn't add a separate 'gate' flag, because the exit code already is the gate. `record` is the
exception: it returns your agent's own exit code, because it wraps your agent."

### Q82. What input formats does it read?
**Tags:** formats, ingest, OpenTelemetry, Claude Code, Codex, ATIF
**Say it like this:**
"Its own simple JSON format, its own recordings, Claude Code session logs, Codex logs, ATIF
trajectory files, and OpenTelemetry trace exports in both common naming styles. It detects the
format automatically from the file's shape. A few research-dataset formats are supported only
inside the benchmark tool."
**Follow-ups:**
- *"Any interesting design choice there?"* → "For Claude Code logs, every model step is named just
  'assistant', with the model version stored separately. So if you upgrade the model, the runs
  still line up and only the content differs."
- *"What if a file has unknown fields?"* → "They're kept and a warning is shown. The tool doesn't
  crash. But a line that can't be read at all is an error, because silently dropping a step would
  move the split."

### Q83. What did you do for security?
**Tags:** security, localhost, DNS rebinding, API keys
**Say it like this:**
"It's local-first. The browser view only listens on your own machine. It also rejects requests
whose host name isn't localhost, which blocks a known trick where a malicious website points its
own domain at your machine to read local data. API keys are never written to recordings. And the
optional AI narration only uses a local model."

### Q84. What is the AI narration feature (the judge), and why can't it change the answer?
**Tags:** judge, LLM narration, Ollama, explainability
**Say it like this:**
"It's optional. A local model writes a short explanation of the split in plain English. But it
can't move the split. It only sees a few steps around it, it's told not to mention step numbers,
and the step number comes from the algorithm, not from the model. A check rejects any explanation
that disagrees. Its output is labelled 'AI, unverified' and never affects the exit code."

### Q85. What's the web view built with?
**Tags:** UI, Leptos, WebAssembly, axum, frontend
**Say it like this:**
"The server is axum, a Rust web framework. The page is Leptos, a Rust framework that compiles to
WebAssembly and runs in the browser. The built page is bundled into the program itself, so
`amberfork serve` needs nothing else. The design rule is 'what's the same fades, what's different
glows': matching steps are grey, and the split is amber."

### Q86. Tell me about a bug you found and fixed.
**Tags:** bug, debugging story, step zero, API key, lucky seed
**Say it like this (pick one):**
- **Step zero:** "Two unrelated runs got 'split at step zero, 97% confident'. I found it from a
  failed experiment. The fix was to refuse when nothing matches, and I proved the fix didn't change
  any published number."
- **API key:** "While preparing for interviews I found replay was dropping the API key when
  forwarding to the real provider. I wrote a failing test first, then fixed it so the key is
  forwarded but still never saved."
- **Lucky seed:** "My first headline number came from a lucky random seed. I corrected it
  publicly."
- **Release:** "A file reference outside the package made one version impossible to publish. I
  fixed it and released the next version instead."

### Q87. What dependencies did you choose and why?
**Tags:** dependencies, reqwest, rustls, serde, tokio
**Say it like this:**
"Few, and on purpose. serde for JSON. tokio only at the networking edges. axum for servers.
reqwest with rustls for HTTP, so it doesn't depend on the system's OpenSSL and stays a single
program. clap for the command line. A licence and advisory checker runs in CI. I even hand-wrote a
small timestamp parser instead of adding a date library."

### Q88. How did you organise your work?
**Tags:** process, workflow, notebook, vertical slices, commits
**Say it like this:**
"Small steps. A quick prototype first, then one feature at a time, with tests written first and a
review before each commit. And a notebook: for every experiment I wrote what I expected, what
happened and what I decided, including the failures. It has about 97 entries. Commit messages
follow a standard format, and each feature links to an issue."

---

# amberfork — behavioral questions, lessons, and curveballs

### Q89. What did you learn from this project?
**Tags:** lessons, learning, reflection
**Say it like this:**
"Mostly that testing honestly matters more than the clever part. I had a nice algorithm. The
locked test set and the rules I wrote down before looking at results are what told me where it
didn't work. Second, that the easy test can hide the real question. My first test proved the tool
handles noise, but the real question was whether it finds real failures. Third, I learned a lot
about Rust, async code, and shipping software that installs cleanly on five platforms."

### Q90. What would you do differently?
**Tags:** do differently, regrets, hindsight
**Say it like this:**
"I'd build the 'just ask an AI model' comparison at the very start, not near version 1.0. I'd test
on real failures much earlier, before polishing the tool around planted ones. And I'd test the
choices I made on instinct, like the gap costs, instead of only the ones I was unsure about."

### Q91. What would you build next?
**Tags:** next steps, roadmap, future work
**Say it like this:**
"Three things. First, a better real-world test, where the runs can actually go different lengths
before the failure. Second, handling long runs with a cheaper alignment and tree-shaped runs with
sub-agents. Third, small replay fixes: answering repeated requests in order, and making
recordings safer to share by hiding sensitive content."

### Q92. If the method doesn't work on real failures, what's the point?
**Tags:** value, criticism, so what, impact
**Say it like this:**
"Three things. Replay works, and that's measured: zero false alarms against about 80% for live
comparisons. Lining up still beats step-by-step comparison on real runs, by a small but real
margin, so when two runs share a start, the view is better. And the finding itself is useful:
two good runs of the same agent already share only about a third of their steps. Anyone building
agent tests should know that before trusting a 'diff two runs' tool."

### Q93. Why should we hire you, given the main idea partly failed?
**Tags:** hire, failure, resilience, curveball
**Say it like this:**
"The idea failed in one setting, and I found that out quickly and honestly, then built the version
that works. At a job, the costly failure is the one that ships with a number that looks good but
isn't true. I set up my process so I couldn't do that to myself, and I followed my own stop rules
even when it meant retiring my own work."

### Q94. Did you use AI tools to write the code?
**Tags:** AI assistance, Copilot, Claude, honesty, authorship
**Say it like this (adjust to what's true for you):**
"Yes, I used AI coding tools for a lot of the implementation, like most people do now. The
decisions were mine: what problem to solve, the rule for finding the split, how to test it, when
to stop, and when to change direction. The test-first steps and the benchmark check in CI are
what let me trust the code. I'm happy to go deep on any part of it."
**Follow-ups:**
- *"How do you know the AI code is correct?"* → "Tests written first, a benchmark that fails the
  build if a score moves, review before each commit, and measurements I can re-run. I also found
  real bugs myself, like the API key one."

### Q95. What was the hardest part?
**Tags:** hardest, challenge, difficult
**Say it like this:**
"Technically, the 'prove it' feature. It has to deal with a random model, real network calls, and
'not sure' results, and still never point at the wrong step. Non-technically, accepting the
results that went against me and changing the direction of the project instead of tuning until
the numbers looked good."

### Q96. How did you handle a disagreement or a hard decision?
**Tags:** decision making, trade-off, judgment
**Say it like this:**
"The clearest one was the real-failure dataset where AI models beat my tool. I could have kept
adjusting my tool until it won. Instead I wrote down one fix and a stop rule in advance: if the
fix doesn't help, retire the dataset. It didn't help, so I retired it and published that. It was
a hard call, but it kept the numbers honest."

### Q97. How do you prioritise what to build?
**Tags:** prioritization, scope, product sense
**Say it like this:**
"Build only what a measured need asks for. I planned 14 packages and shipped with 5. Features like
storage and clustering stayed in the backlog because nothing needed them yet. And the biggest
priority change, moving to replay, came from a measurement, not a feeling."

### Q98. How did you work with feedback or review?
**Tags:** feedback, code review, collaboration
**Say it like this:**
"Every feature was a small step that got reviewed before committing: here's the change, here's
why. Reviews caught real bugs. One example: a loop in the narrowing logic that would have kept
going past a step it couldn't fix."

### Q99. Explain the project to a non-technical person.
**Tags:** non-technical, analogy, simple
**Say it like this:**
"Two recordings of an assistant doing the same job, and one went wrong. The tool lines them up
like two drafts of a document, ignores small stuff like 'tried twice', and highlights the moment
they really went separate ways. Then it can re-run the bad one with that moment fixed, to check it
was really the cause."

### Q100. How would you turn this into a hosted product or service?
**Tags:** system design, scale, SaaS, hosted, architecture
**Say it like this:**
"Agents send their traces to an upload endpoint, which puts them in a queue. Workers convert them
to the common format and store them: details in a database, large step contents in file storage,
deduplicated. For each agent and task, keep a set of good reference runs. Comparisons run on
separate workers that scale out. Because the core always gives the same answer, results can be
cached by the two run IDs and the settings fingerprint. In CI, the replay check pulls the
recording and posts the result to the pull request, since that's the part that's proven to work.
The 'prove it' re-runs go in sandboxed containers with a cost budget, because each check means
several real agent runs."
**Follow-ups:**
- *"Biggest risks?"* → "Privacy: traces contain user data, so you'd need hiding of sensitive
  content and separation between customers. Noise: you can't alert on every live difference,
  because 97% of good pairs differ. Cost: alignment grows with the square of run length, so you
  need limits."

### Q101. What's the most complex code in the project?
**Tags:** complex code, hardest code
**Say it like this:**
"Either the alignment with three tables and the trace-back without stored arrows, or the code that
re-runs the agent and narrows down the cause. That one is async, can fail, works with a random
model, and must never let a 'not sure' result narrow things down wrongly."

### Q102. Is this research or a product?
**Tags:** research vs product, positioning
**Say it like this:**
"Both. It's a shipped tool you can install, with tests, releases and docs. But I ran it like a
research project: hypotheses, locked test data, and published negative results. The research
changed the product."

### Q103. What's the business value for a company like ours?
**Tags:** business value, relevance, company fit
**Say it like this:**
"For any team shipping AI agents, the expensive problem is a change that quietly breaks behaviour.
Replay as a CI check catches that offline, with no API cost and no false alarms from randomness.
More broadly, what I'd bring is the habit of measuring AI systems honestly: locked test sets,
fair baselines, and publishing what doesn't work."

### Q104. What did you find surprising?
**Tags:** surprise, unexpected result
**Say it like this:**
"How different two good runs are. Two runs of the same agent on the same task, both passing, share
only about a third of their steps. And that giving an AI model both runs made it worse at finding
the error than giving it only the failed run."

### Q105. What would a critic say about this project, and how do you answer?
**Tags:** criticism, weaknesses, skeptic
**Say it like this:**
"They'd say the headline is on planted failures and it doesn't work on real ones. I agree, and I
say it first. They'd say 35 test cases is small. True, so I always give a range. They'd say replay
is an old idea. Also true. I didn't invent it; I measured how much it helps for agents. And they'd
say the 'prove it' number is from a toy agent. Correct: it shows the pipeline works, not
production accuracy."

### Q106. Quick-fire facts (if the interviewer fires short questions)
**Tags:** rapid fire, quick facts, settings, numbers
**Say it like this:**
- "Gap costs? 0.6 to open, 0.3 to extend."
- "Match cutoff? 0.3."
- "Steps needed to recover? 2."
- "Step limit? 2,000 by default."
- "Re-runs for prove-it? 3."
- "Exit codes? 0 match, 1 split, 2 problem."
- "Language? Rust, 2024 edition, minimum 1.88."
- "Licence? MIT. Published on crates.io."
- "Test set? 35 locked cases, 91% within three steps."
- "Biggest finding? Two passing runs share about a third of their steps."

---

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
