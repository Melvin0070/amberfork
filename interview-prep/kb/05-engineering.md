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
