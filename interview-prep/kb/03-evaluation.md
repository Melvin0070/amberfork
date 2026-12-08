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
