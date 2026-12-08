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
