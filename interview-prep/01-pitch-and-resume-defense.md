# 01 · What to say, in plain words

This file is the **talking** part. Everything here is written the way you'd actually say it in
an interview: short sentences, normal words. Files 02 and 04 are for *understanding* the
details. You don't need to say those words out loud.

A few rules for how you talk about it:
- Say "I", not "we". It's your project.
- Short sentences. Pause. Let them ask the next question.
- If a word sounds like a buzzword, swap it for what it means. "Pre-registered" becomes "I
  wrote down the rules before I looked at the results."
- One number at a time. Don't stack five numbers in one breath.

The project is called **amberfork** (say "amber-fork"). Fix the "Amberfolk" spelling on your
resume.

---

## 1. "Tell me about this project"

### Short version (about 20 seconds)
> "So it's a debugging tool for AI agents, written in Rust. Say you have an agent run that failed,
> and a similar one that worked. My tool lines the two runs up step by step and shows you where
> they actually went different. The tricky part is that agents are messy. They retry, they reword
> things. So a simple side-by-side comparison falls apart, and I had to handle that."

### Longer version (about a minute, if they say "go on")
> "The problem I kept hitting was this. If you compare two agent runs step 1 with step 1, step 2
> with step 2, one extra retry early on throws everything off. After that point every step looks
> different, even though nothing really changed.
>
> So I borrowed an idea from biology. When scientists compare two DNA strands, they line them up
> and allow for gaps, so one extra letter doesn't wreck the whole comparison. I did the same thing
> with agent steps. A retry just becomes a small gap, and the two runs line up again after it.
>
> Then I needed to decide where the real split is. My first idea was 'the first step that's
> different'. That scored zero, because the first difference is almost always a harmless retry. So
> I changed the rule to: the split is the first difference that *never comes back*. That worked a
> lot better.
>
> I also tested it properly. On my test set it found the split within three steps about 91% of the
> time, against 49% for the simple approach. Then I tried it on real failures, and honestly, it
> didn't work well there. I published that too, and it changed what the tool focuses on."

### If they ask "what changed?"
> "I found that two runs of the same agent that *both worked* still look really different from
> each other. They only share about a third of their steps. So comparing two separate runs can't
> tell a real failure from normal randomness.
>
> So I switched approach. You record one good run, and then you replay your agent against that
> recording. Every time the agent asks the model something, the tool answers from the recording.
> The two runs stay identical until your change actually makes the agent do something different,
> and then the tool tells you exactly where. When I measured it, that gave zero false alarms,
> where comparing two live runs gave false alarms about 80% of the time."

### If they ask "what did you learn?"
> "Honestly, the testing taught me more than the algorithm did. I set up the tests so I couldn't
> fool myself, and they told me where my idea didn't work. That's what pushed the tool in a
> better direction."

---

## 2. Your three resume lines: what to say if they point at one

### Line 1: "Rust debugger, 11 crates, 34k lines, 5 release targets…"

**If they ask what it is:** use the short version above.

**If they ask about the size:**
> "It's split into 11 Rust packages. The core logic is kept separate from anything that does
> networking, so the core is easy to test and always gives the same answer. A big chunk of the
> code, almost 40%, is actually the testing and benchmark setup."

⚠️ Check the line count before the interview. Today it's about **42k lines** of Rust, or about
**31k** if you leave out blank lines and comments. "34k" doesn't match either. Either update
the resume to "~40k", or be ready to say: *"Around 40 thousand lines with tests, about 30
thousand of actual code."*

**If they ask about "5 release targets":**
> "You can install it on Mac (Intel and Apple chips), Linux (two chip types) and Windows. Each one
> gets built and tested on its own machine type, so I know the binary actually runs."

**If they ask "what's Needleman-Wunsch?":**
> "It's a classic way to line up two sequences, originally from biology. You build a table that
> works out the cheapest way to match one list against the other, where matching similar items is
> cheap and skipping an item costs a bit. 'Affine gap' just means one long skip is cheaper than
> lots of little ones. That matters for agents, because a retry loop is one event, not five
> separate problems."

### Line 2: "91% vs 49%, sealed test split, n=35, published where it lost"

**What to say:**
> "To test it, I needed failures where I knew the right answer. So I took real agent logs, joined
> the start of one to the end of another at a known point, and added harmless noise like retries
> and reworded steps. Then I checked whether the tool found the join point.
>
> I kept a set of test cases locked away and only ran on them once per release, so I couldn't tune
> the tool to them. On those, it landed within three steps of the right answer 91% of the time.
> The basic approach got 49%."

**If they ask "why within three steps, not exact?":**
> "Exact was about 49%, and it jumped around a lot depending on the random noise. So I decided up
> front to report the 'within three steps' number, since that one was stable."

**If they ask "isn't that test a bit artificial?":**
> "Yes, and I say that clearly. The failures are planted, so it mostly shows the tool can handle
> noise. That's exactly why I then tested it on real failures, and that's where it didn't hold
> up. I published those results too."

### Line 3: "Replay verification, patches runs, delta debugging, 87%, n=15"

**Explain it like this:**
> "This is the 'prove it' feature. Once the tool says 'the runs split here', you might ask, is
> that really the cause? So it takes the bad run, swaps in what the good run got at that step,
> and runs the agent again. If the agent now does the right thing, you've confirmed the cause.
>
> It runs it three times and goes with the majority, because AI models are random. If the runs
> disagree, it says 'not sure' instead of guessing. And if a few steps were swapped, it narrows
> them down to the smallest set that still fixes the run. That narrowing method is called delta
> debugging."

**Be upfront about the 87% (say this before they dig):**
> "To be fair about that number: I tested it on a small two-step agent running on a tiny local
> model, with the randomness turned up on purpose. 13 out of 15 were confirmed, and it never got
> stuck on 'not sure'. So it shows the whole thing works end to end. It's not a claim about big
> production agents."

---

## 3. The story, in one breath each

Memorize the order. Most answers fit into one of these steps.

1. **The idea:** compare a failed agent run to a good one and find where they split.
2. **Quick prototype in Python:** lining them up worked well. "First difference" scored zero.
3. **Built it properly in Rust:** set aside locked test cases, got 91%.
4. **Caught my own mistake:** my first headline number came from a lucky run. I switched to the
   stable number.
5. **Tried real failures four times:** it didn't really work. I published all four.
6. **The big finding:** two good runs already look very different from each other.
7. **The change:** record once, then replay. Zero false alarms.
8. **The "prove it" feature:** swap in the good step, re-run, confirm the cause.

---

## 4. Numbers to remember (just these)

| what | say it like this |
|---|---|
| Main result | "within three steps 91% of the time, versus 49%" |
| Test size | "35 locked test cases" |
| Exact step | "about half the time exactly" |
| First-difference rule | "scored zero" |
| Two good runs | "share only about a third of their steps" |
| Live comparison false alarms | "about 80%" (56 of 70) |
| Replay false alarms | "zero" (0 of 35) |
| Prove-it feature | "13 out of 15 confirmed" |
| Speed | "a run of 2,000 steps takes about half a minute" |
| Where AI judges beat it | "on one real-world set, asking GPT-style models did better" |

---

## 5. Things not to say

1. ❌ "It uses embeddings / AI similarity." ✅ "It compares the actual words in each step. I
   tried AI embeddings and they weren't better, so I kept the simpler one."
2. ❌ "It beats asking an LLM." ✅ "On real failures, asking an LLM did better on one dataset."
3. ❌ "91% accurate at finding bugs." ✅ "91% within three steps on planted failures."
4. ❌ "It finds the root cause by comparing two runs." ✅ "Comparing two separate runs turned out
   to be too noisy. Replay is what works."
5. ❌ "I proved affine gaps are better." ✅ "I went with that from how it's done in biology. I
   didn't test the alternative."
6. ❌ Sounding unsure about your own choices. If you don't know, say: "I didn't measure that. Here's
   how I'd check it."

---

## 6. Handy phrases for buying time or being honest

- "Good question. Let me draw it." (Then draw two rows of boxes and lines between them.)
- "Honestly, that part didn't work, and here's what I learned from it."
- "I didn't test that, but here's how I would."
- "The short answer is X. Want me to go deeper?"
- "So basically…" (fine to say; it makes you sound natural)
