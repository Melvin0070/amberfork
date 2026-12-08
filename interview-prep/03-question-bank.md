# 03 · Interview questions, with natural answers

Every answer is written to be **said out loud**: plain words, short sentences. Don't memorize
them word for word. Get the idea and say it your own way. Aim for 20–40 seconds each, then
stop and let them ask more.

● easy · ●● they're digging · ●●● tough or skeptical interviewer

---

## A. The basics

**● What problem does it solve?**
> "When an AI agent fails, you usually have a run that worked and a run that didn't, and you
> want to know where they went different. Reading two long runs side by side is painful, and a
> simple comparison gets confused by retries. My tool lines them up properly and points at the
> step where things really split."

**● Who would use it?**
> "Someone building an agent who changed something, like a prompt or a tool, and wants to know if
> it changed the agent's behaviour, and where. The main use now is in automated tests: record a
> good run once, then check every new change against it."

**●● Why not just use an existing tool like LangSmith?**
> "Those are great for storing and viewing traces. Mine is a small command-line tool that runs
> locally, with no account and no API key, so it fits easily into automated tests. The part I
> focused on was the matching between two runs and measuring how well it works. I wouldn't say it
> replaces those tools. It does one narrow job."

**●● Why Rust?**
> "I wanted a single program people can install easily on any machine, and the core algorithm is
> heavy, so speed matters. Rust's type system also helped me make mistakes hard to write. The
> downside is it's slower to experiment in, so I did the first prototype in Python. I only moved
> to Rust once I knew the idea worked."

---

## B. How the algorithm works

**● How does it line up two runs?**
> "It's an old technique from biology for lining up DNA. You build a table. Each cell answers:
> what's the cheapest way to match the first few steps of run A with the first few steps of run
> B? At each point you can pair two steps, which is cheap if they're similar, or skip a step on
> one side, which costs a bit. The table fills up, and at the end you trace back to get the best
> matching."

**●● What's an "affine gap" and why do you need it?**
> "It just means the first skipped step costs more and each extra one costs less. That matters
> because a retry or a detour is really one event. If every skipped step cost the same, a
> three-step detour could get matched in a weird, scattered way, and the tool would think there
> were lots of small problems instead of one."

*If they ask "did you test that against the simpler version?":*
> "No, I didn't. I went with it because that's the standard approach in biology for the same
> reason. It'd be an easy experiment to add."

**●● How do you decide if two steps are "the same"?**
> "I take the step's name and its output and compare the words. Basically: how much of the text
> overlaps, in order. If they share most of their words, they count as matching. I only use the
> output, not the input, because the input mostly repeats the previous step's output."

**●●● Why not use AI embeddings for similarity?**
> "I tried. I ran a fair test, and embeddings came out about the same as simple word comparison.
> Since they weren't better, I kept the simple version. It's faster, it doesn't need a model
> download, and it always gives the same answer. The code is set up so you could swap embeddings
> in if they ever beat it."

**●●● How do you decide where the split is?**
> "My first idea was 'the first step that's different'. That scored zero. The first difference is
> almost always just a retry. So the rule became: the split is the first difference that the runs
> never recover from. If they go back to matching for two steps in a row, it was just a blip. I
> tried one step and three steps as well, and two worked best."

**●● How sure is the tool about its answer?**
> "It gives a confidence score based on how different the steps are at the split. On my test set
> that score was actually meaningful: low-confidence answers were usually wrong, high-confidence
> ones were usually right. On one real-world dataset, though, it gave a wrong answer with high
> confidence. So I treat it as a useful hint, not a promise."

**●●● How fast is it? What happens with really long runs?**
> "It compares every step with every other step, so time and memory grow with the square of the
> length. A run of 500 steps takes a couple of seconds. 2,000 steps takes about half a minute and
> about 150 megabytes. I put a limit at 2,000 by default, so it tells you up front instead of
> looking frozen.
>
> To make it scale, I'd only compare steps that are near each other, since runs of the same task
> stay roughly in line. I'd also use a known trick that cuts memory to almost nothing. And I'd
> make each step comparison cheaper."

**●●● Agent runs can be trees, with sub-agents and parallel calls. Why treat them as a list?**
> "Fair point. I kept it as a list on purpose, because lining up lists is well understood, and
> most of the real traces I had were basically lists. Tree matching is on my list for the next
> version. The risk right now is that parallel calls coming back in a different order look like a
> difference."

**●● What happens if the two runs have nothing in common?**
> "That was actually a bug I found. It used to say 'they split at step zero' with high confidence,
> which isn't really a finding, it's just two unrelated runs. Now it refuses and says 'these runs
> have nothing in common', unless you tell it to go ahead anyway."

---

## C. Testing and results

**● What does 91% mean?**
> "I had 35 test cases I kept locked away. On those, the tool's answer was within three steps of
> the right one 32 times. The simple step-by-step comparison got about half that."

**●● How did you get test cases with a known right answer?**
> "The public dataset I used only has failed runs, no good ones to compare against. So I made my
> own. I took two real agent logs, joined the start of one to the end of the other at a known
> step, and added harmless noise to the start, like retries and slightly reworded steps. Then the
> question is whether the tool finds the join."

**●●● Isn't that kind of rigged in your favour?**
> "A little, yes, and I say so. It mainly shows the tool can handle noise like retries. The fair
> part is the comparison: the simple method got the same test cases and the same word comparison,
> and it lost because of the retries. Without the noise, the simple method does fine. That's
> exactly why I went on to test real failures."

**●● What do you mean by "locked" or "sealed" test set?**
> "I split my data into a practice set and a test set at the start. I tuned everything on the
> practice set only. The test set I ran once per release. I also wrote down my rules and what
> would count as success before looking at results, so I couldn't move the goalposts afterwards."

**●●● 35 cases is tiny. Why should I trust it?**
> "You're right, it's small. That's why I report a range, not just the number: roughly 78 to 97%
> for my tool, versus 33 to 64% for the simple one. The ranges don't overlap, so the difference
> is real. But I wouldn't stand behind '91' exactly."

**●●● Tell me about a time your results went against you.**
> "The best example: I tested on real failures where humans had marked the step that went wrong.
> I also tested just asking an AI model like GPT to find the step. The AI models did better. My
> tool scored zero exact matches.
>
> When I dug in, the two runs in each pair didn't share a single step name, because they came
> from different systems. So my tool had nothing to line up and kept answering 'step zero'. I
> tried a fix, and I'd decided in advance that if it didn't help, I'd drop that dataset. It
> didn't help, so I dropped it and wrote it up as a failed experiment."

**●●● What was the biggest finding?**
> "I tested on a big public set where the same agent ran the same task many times. Some runs
> passed, some failed. What I found is that two runs that *both passed* already look really
> different, sharing only about a third of their steps. So my tool flagged a 'split' 97% of the
> time even when nothing was wrong. Comparing two separate live runs just can't spot failures.
> That's what made me switch to record and replay."

**●● How did replay fix it?**
> "You record a good run once. Then when you run the agent again, the tool answers every model
> call from that recording. So the new run is forced to be the same as the old one, until your
> change actually makes the agent ask something different. Then it stops and tells you exactly
> where. In my tests that gave zero false alarms, against about 80% for comparing two live runs."

**●●● Isn't replay's perfect score kind of obvious?**
> "Yes. If you match requests exactly, of course you catch the change. The point of that test was
> to make sure the real tool works on real recordings without bugs, and to show how bad the
> alternative is. Telling you the first changed request isn't the same as telling you the cause.
> I'm careful to say that."

**●● What did you compare against?**
> "A random guess, the simple step-by-step comparison, a version that only looks at step names
> and not content, and on the real-world data, AI models. Everything ran on exactly the same
> cases."

---

## D. Replay and the "prove it" feature

**●● How does recording work?**
> "Your agent normally talks to OpenAI or whoever. My tool sits in the middle on your own machine.
> It passes every request through and saves each request and answer to a file. It never saves
> your API key, only a short list of harmless headers. The message content is saved as-is, and it
> warns you about that."

**●●● Agents create random IDs every run. How does replay still match?**
> "That was the main practical problem. Tool calls get a fresh random ID every time, so nothing
> would match after the first tool call. I replace those IDs with simple numbered placeholders in
> order, so the matching works and it still knows which result belongs to which call. I kept that
> narrow, so a real ID in your data still counts as a difference."

*If they ask "what if the agent sends the exact same request twice?":*
> "Right now it gives back the first saved answer both times. If the agent was retrying and
> expected a different answer, that's a gap. The fix is to hand out the saved answers in order."

**●●● Walk me through the "prove it" feature.**
> "Once the tool says 'the runs split at this step', I take the bad recording and swap in what the
> good run got at that step. Then I re-run the agent. Before that step, everything is replayed.
> After it, the agent's requests change, so they go to the real model. Then I compare the new run
> with the good one. If they now match, the swap fixed it, so that step was the cause.
>
> I do it three times and take the majority, because the model is random. If it's a tie, it says
> 'not sure' instead of guessing."

**●●● What's delta debugging, and why use it?**
> "Sometimes more than one step needs fixing. Delta debugging is a known method for finding the
> smallest set of changes that still fixes the problem. You try half, then the other half, then
> smaller pieces, until you can't remove anything. I used it instead of plain halving because
> plain halving assumes there's only one cause, and it gets stuck if there are two."

**●●● The model is random. Doesn't that mess up the narrowing?**
> "It could, so I was careful. A 'not sure' result never counts as 'fixed'. So randomness can stop
> the narrowing early, but it can't make it pick the wrong steps."

**●●● Be honest, what does 87% really show?**
> "That the whole chain works end to end with a real model. It was a small two-step agent on a
> tiny local model, with randomness turned up on purpose. 13 out of 15 were confirmed.
>
> The two that weren't are kind of interesting. The fix was right, but the next step was also
> random on its own, so the re-run still came out different. That's why the answer has a 'not
> sure' option and isn't just yes or no. It doesn't prove anything about big production agents."

**●●● Does the "prove it" feature work with OpenAI?**
> "It's only been tested with a local model. While preparing for this, I actually found a bug:
> when it forwarded requests to the real model, it was dropping the API key. The local model
> doesn't need a key, so nobody noticed. I wrote a test that showed the problem, then fixed it.
> Now the key goes to the provider but still never gets saved to the file."

**●● Can replay test a new model version?**
> "No. The answers come from the recording, so if you only swap the model, nothing changes. Replay
> tests your own code, assuming the model says the same thing."

---

## E. Engineering and how you worked

**●● Why 11 packages? Isn't that a lot?**
> "I planned 14 at first and cut it down. Early versions had only five, and I added more only when
> I needed them. The main idea is that the core logic doesn't do any networking or file access.
> That keeps it easy to test, and it always gives the same answer. The networking bits sit around
> the edges."

**●● How did you test it?**
> "I wrote tests first, one small feature at a time. There are around 700 tests: checks on the
> algorithm, a test that throws random inputs at it, snapshot tests for the screen output, and
> full end-to-end tests of the command line. There's also a test that re-runs the benchmark, so if
> I change the algorithm and the score moves, the build fails."

**●● Why do the exit codes matter?**
> "It follows the normal Unix tool convention: 0 means the runs match, 1 means they split, 2 means
> something went wrong. That way it drops into any test script without extra setup."

**●● Anything you did for security?**
> "It's all local. The web view only listens on your own machine, and it rejects requests that
> come from a different website, which blocks a known browser trick. API keys never get written to
> the recording files."

**●● Tell me about a bug you found.**
Pick one:
- **The step-zero bug:** two unrelated runs got "split at step zero, very confident". Fixed by
  refusing to compare them.
- **The lucky number:** "My first headline number turned out to come from a lucky random seed. I
  corrected it publicly and switched to the stable number."
- **The API key bug:** found while preparing for this interview (see section D).
- **The release bug:** "One release couldn't be published because a file path pointed outside the
  package. I fixed it and released the next version instead."

**●● How did you organise the work?**
> "Small steps. I'd prototype, then build one feature at a time with tests first. And I kept a
> notebook: for every experiment I wrote down what I expected, what happened, and what I decided,
> including the ones that failed. It has about 97 entries now."

**●● Did you use AI to help write it?**
Answer honestly. Something like:
> "Yes, I used AI tools for a lot of the coding, like most people do now. The decisions were mine:
> what problem to solve, the rule for finding the split, how to test it, and when to change
> direction. The tests and the benchmark checks are what let me trust the code. Happy to go deep
> on any part."

---

## F. Choices you made, one line each

| choice | say |
|---|---|
| Line up instead of compare step by step | "Retries shift everything, so a simple comparison breaks." |
| Whole-run matching | "I need to account for every step, including the bad ending." |
| Cheaper long gaps | "A retry loop is one event, not many." |
| Simple word comparison | "Embeddings weren't better, and simple is faster and predictable." |
| Output only | "The input mostly repeats the last step." |
| 'Never recovers' rule | "'First difference' scored zero." |
| Refuse unrelated runs | "Saying 'step zero' there was misleading." |
| Record and replay | "Two separate runs are too different to compare." |
| Three re-runs and a majority | "The model is random, so I don't trust one run." |
| Delta debugging | "There might be more than one cause." |
| 2,000-step limit | "Better to say no up front than look frozen." |

---

## G. "What would you do next?"

> "Three things. First, test the choices I made on instinct, like the gap costs. Second, build a
> better real-world test, where the runs can actually go different lengths before the failure,
> because my last attempt couldn't tell my method from the simple one. Third, make it handle long
> runs, and tree-shaped runs with sub-agents."

---

## H. Quick facts if they fire questions

- **Settings:** gap cost 0.6 to open, 0.3 to extend. Matching cutoff 0.3. Two steps to recover.
  2,000-step limit. Three re-runs.
- **Exit codes:** 0 match, 1 split, 2 problem.
- **Built with:** Rust. The web view uses a Rust web framework compiled to run in the browser.
- **Reads:** its own format, Claude Code logs, Codex logs, and OpenTelemetry traces.
- **License:** MIT, published on crates.io.

---

## I. Curveballs

**"If it doesn't work on real failures, what's the point?"**
> "Replay works, and that's measured: zero false alarms. Lining up runs still beats the simple
> comparison, even on real runs, by a small but real margin. And the finding itself is useful:
> two good runs of the same agent already share only about a third of their steps. Anyone building
> agent tests should know that."

**"Why hire you for a project that partly failed?"**
> "The idea failed in one setting, and I found that out quickly and honestly, then built the
> version that works. At a job, the costly failure is the one that ships with a number that
> looks good but isn't true. I set things up so I couldn't do that to myself."

**"Explain it to someone non-technical."**
> "Imagine two recordings of an assistant doing the same job, and one went wrong. The tool lines
> them up like two drafts of a document, ignores small stuff like 'tried twice', and highlights
> the moment they really went separate ways. Then it can re-run the bad one with that moment
> fixed, to check it was really the cause."

**"What's the hardest code in it?"**
> "The part that re-runs the agent and narrows down the cause. It's dealing with a random model,
> real network calls, and 'not sure' results, and it still has to never point at the wrong step."
