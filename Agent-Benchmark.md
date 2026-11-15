# Agent benchmark

> **Correction (2026-11-15).** A review of all 480 E13 transcripts found that no C trial building a program from
> scratch received its reference card (0 of 39): the card was just over the agent's 30 KB tool-output limit, and the
> agents went ahead without it. Every plain AIL trial from scratch received its card (39 of 39). So on those tasks E13 compared AIL with its card
> against C without one; Rust, whose card fit, is the like-for-like comparison there. The published figures stand as
> measured, read with that in mind. E14 splits long docs, tells every arm that DOCS is a reference to consult as needed,
> and records what each trial read.
>
> **Where AIL stands.** Models have seen far more C than AIL, and until they have seen AIL an agent needs more
> iterations and more tokens in AIL than in C. E13 shows that. We believe adaptation (models that have seen AIL, and a
> card written for them) and AIL's tooling (diagnostics that print the corrected line, `ail ask`, `ail card`) can close
> the gap, and the next runs measure how far it has closed. The primary measure from E14 on is iterations to working
> code on new code and on changes ([ADR 0916](https://github.com/kksimp/ail/blob/main/docs/decisions/0916-agent-end-to-end-benchmark.md)).

**Does AIL make an AI agent better at engineering software, not just at generating code?** This page reports one controlled run of 480 trials, losses first. The same model gets the same tasks, specs, hidden tests, docs budget and limits in five setups, and the harness records what happened. Nothing below is self-reported by the agent.

**Short answer from this run: no, not yet.** AIL agents finished as many tasks as C and Rust agents, and every arm hit the same two spec gaps. But C and Rust agents needed fewer correction rounds, read less context and cost less. AIL's agent tools narrowed the gap and won on the small fix tasks in an existing codebase. They did not close it.

Run: 2026-11-15, model `claude-sonnet-5-5`, harness at commit `40eec283`, 480 of 480 planned trials, $41.82, no invalid trials, no trial stopped by a cap, no nudges needed. Raw data: [`agentbench-e13` release](https://github.com/kksimp/ail/releases/tag/agentbench-e13).

## Headline

8 tasks, 12 trials per task and setup, 96 trials per setup.

| Setup | Correct (of 96) | Mean fix rounds | Trials with no fix round | Median output tokens | Median context tokens read | Median cost |
|---|--:|--:|--:|--:|--:|--:|
| AIL, plain | 85 | 0.97 | 31 | 3,194 | 231k | $0.117 |
| AIL, with agent tools | 83 | 0.88 | 42 | 2,690 | 202k | $0.090 |
| AIL, core card + tools | 83 | 1.55 | 25 | 2,690 | 193k | $0.089 |
| C | 85 | **0.38** | 62 | 2,570 | 124k | **$0.070** |
| Rust | 85 | 0.47 | **67** | **2,466** | **120k** | $0.072 |

- **Completion is a tie.** Every failed trial in every arm failed for one of the same two reasons, both gaps in our task specs (see [Two spec gaps](#two-spec-gaps)). With those two hidden cases set aside, every arm is at 96 of 96.
- **C and Rust needed fewer corrections.** 62 C and 67 Rust trials of 96 never had a failing build, test or check, against 25 to 42 in the AIL arms. On the three small tasks, C and Rust averaged 0.03 to 0.06 fix rounds, AIL 0.67 to 1.75.
- **AIL cost about 25% to 65% more per trial** at the median, because its agents took more turns and so re-read more context. Output tokens were close (within about 10% for the tools arm).
- **The agent tools helped.** Against plain AIL, the tools arm cut output tokens by 16%, median cost by 23%, and raised trials with no fix round from 31 to 42.
- **The smaller card hurt.** The core-card arm (about 3,000 tokens of card instead of the full 9,400) cost no more but needed the most fix rounds of any arm.

## The six questions

1. **Task completion.** No difference. 85, 83, 83, 85 and 85 of 96. Seven of the eight tasks were finished in every trial of every arm, apart from one trial each of two AIL arms on `stock-locations` (a spec gap). `depgraph` failed in 57 of 60 trials, for one hidden case in every arm.
2. **Correctness.** A trial is correct only if it builds and passes every hidden case (stdout, exit code and, on the stock tasks, stderr); the agent sees only a subset through `./test`. Of the 59 incorrect trials, none failed to build and none failed more than one hidden case. All 59 failed one of two cases, `usage-bad-name` (`depgraph`, 57) and `loc-usage-where-bad` (`stock-locations`, 2). No language's programs were more often "compiles but wrong".
3. **Token efficiency.** AIL did not reduce what agents read or wrote. Median output tokens: Rust 2,466, C 2,570, AIL with tools 2,690, plain AIL 3,194. Median context read (input plus cache): C and Rust about 120k, AIL 193k to 231k. AIL's source is smaller on paper ([Tokens and correction cycles](Tokens-And-Correction-Cycles)), but extra turns cost more than the smaller source saved.
4. **Iteration count.** A fix round is a source version on which a build, test or check failed; versions are told apart by a checksum of `src/` at every logged call. Median versions to green: C and Rust 1, every AIL arm 2. Mean fix rounds: C 0.38, Rust 0.47, AIL 0.88 to 1.55. The gap is largest when writing a program from nothing (`ledger`, `depgraph`) and smallest on changes to existing code. It is not one-way: on `stock-refactor` Rust needed more fix rounds (2.25) than plain AIL (1.42).
5. **Tooling advantage.** Comparing plain AIL with the tools arm isolates the compiler-native tools: same card, same prompt, plus an `AGENTS.md` and an MCP server in the workspace. The agent is never told to use them.
   - The tools arm was cheaper, shorter and needed fewer fix rounds than plain AIL, with the same completion.
   - Unprompted, 73 of 96 tools-arm trials ran an `ail` tool beyond the build, mostly `ail card` (58 trials), `ail ask` (49) and `ail fmt` (30). No trial in either tools arm called the MCP server.
   - On the two seeded-bug tasks the tools arm beat every arm: `stock-bugfix` 0.33 mean fix rounds and 816 median output tokens (C 0.83 and 1,223, Rust 0.83 and 981), and `ledger-fix` 0.08 and 766 (C 0.08 and 1,302, Rust 0.08 and 983).
   - On building from nothing the tools did not help enough: `stock` 1.67 fix rounds against C 0.50 and Rust 0.58.
6. **Fairness.** Same model, prompt, tasks, oracle, docs budget within 5%, safety net and caps in every arm; see [Method](#method). Every change made after a pilot result is listed below, and each applied to all arms.

### Per task

Correct of 12, then mean fix rounds, per setup.

| Task | AIL plain | AIL tools | AIL core card | C | Rust |
|---|--:|--:|--:|--:|--:|
| `ledger` (build) | 12, 1.83 | 12, 1.33 | 12, 3.50 | 12, 0.08 | 12, 0.00 |
| `depgraph` (build) | 1, 1.17 | 0, 0.58 | 0, 1.25 | 1, 0.00 | 1, 0.00 |
| `ledger-fix` (fix) | 12, 0.42 | 12, 0.08 | 12, 0.50 | 12, 0.08 | 12, 0.08 |
| `stock` (build) | 12, 1.33 | 12, 1.67 | 12, 2.83 | 12, 0.50 | 12, 0.58 |
| `stock-locations` (change) | 12, 0.50 | 11, 0.67 | 11, 0.83 | 12, 0.50 | 12, 0.00 |
| `stock-decimal` (change) | 12, 0.25 | 12, 0.75 | 12, 0.25 | 12, 0.25 | 12, 0.00 |
| `stock-bugfix` (fix) | 12, 0.83 | 12, 0.33 | 12, 0.50 | 12, 0.83 | 12, 0.83 |
| `stock-refactor` (refactor) | 12, 1.42 | 12, 1.58 | 12, 2.75 | 12, 0.75 | 12, 2.25 |

## Two spec gaps

Both failing hidden cases test a rule our specs imply but never state: that a command-line argument must follow the grammar the spec gives for input lines.

- `depgraph`: `deps "a b"` must exit 1 (usage). The spec defines a name as "one or more of `a-z A-Z 0-9 _ . -`" for input lines, and exit 1 "for a missing, unknown or malformed command". It never says the NAME argument is checked against the name grammar. 57 of 60 trials did not check it, in every arm.
- `stock-locations`: `where a` must exit 1, because SKUs are upper case. The same gap; 2 of 60 trials missed it, both AIL.

These are faults in the tasks, not in any language, and they hit all arms alike. The counted figures above keep them as failures, as the plan fixed before the run. Next runs will state the rule in both specs, and record the change here.

## Tasks

| Task | Kind | What it tests |
|---|---|---|
| `ledger` | build | a CSV report CLI from a spec |
| `depgraph` | build | a dependency-graph CLI: order, cycles, reachability |
| `ledger-fix` | fix | two reported defects in a seeded ledger |
| `stock` | build | a stock-log CLI with average-cost rules |
| `stock-locations` | change | a feature across four existing modules |
| `stock-decimal` | change | an interface change that every module and caller must follow |
| `stock-bugfix` | fix | two bugs whose symptoms show far from their causes |
| `stock-refactor` | refactor | split a one-file program into modules; behaviour checked by hidden cases, structure by a mechanical check |

The four stock change tasks start from an existing codebase the agent did not write, the same four-module program in AIL, C and Rust.

## Method

- **Same model, same prompt** in every arm, apart from the language name. 12 trials per task and arm, numbered before the run and run in trial-major order, so a stop would leave every cell even. No trial was dropped. A trial that hit an API error would be marked invalid and rerun; none did.
- **Hidden tests from an oracle.** A Python reference program generates every expected output, so no arm's author writes the answers.
- **Docs budget.** AIL gets its language card (9,406 tokens). C gets a libc/POSIX card (9,474) and Rust a std card (9,357), measured with the same tokenizers (the mean of several offline tokenizers). The rule: no other language may have more than 5% fewer doc tokens than AIL. The cards hold signatures and pitfalls, never task solutions.
- **Same safety net.** C builds with `-Wall -Wextra -fsanitize=address,undefined`, Rust with overflow checks and debug assertions, and AIL traps on overflow and bad indexes, so memory and overflow faults count as failures in every language.
- **No outside help.** No web access, std only (no crates), a fresh empty agent configuration per trial, and none of the machine's settings, memory or tools.
- **The harness stands in for a human.** If `./test` still fails when the agent stops, it says "keep going", at most twice, and each nudge counts as an intervention. No trial needed one.
- **Caps.** $4 per trial and $190 for the whole run. A trial stopped by a cap counts as a failure. None was stopped.
- **Where it ran:** one Apple Silicon Mac, one trial at a time.

## Changes made after a pilot result

Every change to tasks, cards, metrics or arms made after any pilot trial had returned a number. Each applies to every arm alike. Nothing was changed after the counted run started.

1. **Fix rounds are counted by source version, not by call** (after pilot 1). An agent that ran `ail check`, `./build` and `./test` on one draft had logged three failures, which charged the tools arms for running the tools their kit names. The per-call counts are still in the raw data.
2. **An `ail-core-card` arm was added to the counted plan** (after pilot 1). The `ail-tools` workspace holds both the full card (required by the docs-budget rule) and the core card its kit loads, a doubling no real project has. The new arm has only the core card plus the tools.
3. **Five harder tasks were added** (after pilots 1 and 2). All 14 trials of the first three tasks were correct, so completion could not separate the arms.
4. **The stock spec gained one sentence** (after the stock pilot): "a line ending in `\r` is not a valid event." The two failed stock trials, both AIL, had accepted such a line in a hidden case. The spec's field rules already made it invalid, but the spec never mentioned carriage returns, and AIL's documented `io.read_line` strips `\r\n`. Hidden cases must test only what the spec states. The case stayed unchanged, and the sentence applies to every arm.

Fixed before any scored result: the C card was enlarged from 22.5% under AIL's to parity (AIL's was not cut); API errors became invalid trials, not zeros; the machine's `CLAUDE*` environment was stripped from the agent; the Rust arm and its card were added; a duplicated C-card section was removed.

## Weaknesses

- **One model, one run.** A different model, or a model that has seen more AIL, could change the picture.
- **Familiarity is part of what is measured.** The model has seen far more C and Rust than AIL. That is real for anyone choosing a language today, but it is not a property of the language.
- **Ceiling on completion.** Seven of eight tasks were solved in nearly every trial, so completion could not separate the arms. Harder tasks are needed for that.
- **Two spec gaps** decided every failure (above). Our hidden cases tested an unstated rule, twice.
- **Small programs.** The largest task is a few hundred lines in four modules. Engineering at real scale may differ.
- **The tasks were written by the AIL project.** They were written the same way in all three languages, with one oracle, and their specs and cases are public, but nobody outside the project has reviewed them.
- **AIL's toolchain is new.** A compiler or tool bug counts against AIL, as it would for a user.
- **The MCP server went unused,** so this run says nothing about it.

## What we take from it

AIL does not yet make this agent better at engineering software than C or Rust. It is as reliable, but slower to converge and more expensive. The best AIL result, on localised fixes in existing code with the tools, points at where the tools help: finding and fixing a defect. The next steps are on the AIL side: diagnostics and card coverage for the first-draft errors that drove AIL's fix rounds, and a rerun on harder tasks with the two spec gaps fixed.

## Reproduce

Everything except the model key is in the repository: `tools/agentbench/` (harness, tasks, oracles, cards, plans) at commit `40eec283`. `tools/agentbench/README.md` gives the commands. Raw transcripts and per-trial metrics: [`agentbench-e13` release](https://github.com/kksimp/ail/releases/tag/agentbench-e13).
