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
