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
