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
