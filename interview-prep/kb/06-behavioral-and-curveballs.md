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
