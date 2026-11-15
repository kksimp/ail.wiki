# The compiler as a structured execution backend for agents

An agent normally reaches a compiler by running shell commands and parsing prose. AIL's compiler is built to be called by a program: output is versioned, positions are exact, and fixes are data.

For the practical version, written for the agent that calls these tools, see [For agents](https://github.com/kksimp/ail/blob/main/docs/for-agents.md).

## What exists (specified and on main)

| Capability | Where | What it gives an agent |
|---|---|---|
| JSON diagnostics, schema v1 | ADR 0145 | `"api":1` on each line, start and end position, notes, and `fixes` as anchored edits that apply without re-reading the file |
| One diagnostic per mistake | ADR 0263 | No cascades to triage |
| A clean-run line, a `next:` line on every error, a JSON summary record and fixed exit statuses (`check` 0 or 2, `run` of a program that does not compile 2, a trap 1, `test` 1 on a failure) | ADR 1113, [check.out.1-3 and check.exit.1](https://github.com/kksimp/ail/blob/main/docs/spec/22-tools.md) | An agent can tell "clean" from "did not run", and is told the next command, without parsing prose |
| Budgeted diagnostic forms and `--budget` on every command | ADRs 0880, 0394 | Output sized to a token limit |
| `ail context SYM --budget N` | ADRs 0891, 1020 | One pack (signature, doc, body, effects, callers, tests, rule IDs) instead of opening files one at a time |
| Semantic queries and impact | `ail api`, `ail ask`, ADR 0882 | Affected tests for a change |
| `ail verify --diff` | ADR 0909 | One report: proved, tested, unverified, failures |
| `ail test --bundle-failure` | ADR 0910 | One file that reproduces a failing test (seeds, recording, message) |
| `ail task` protocol | ADR 0917 | `start`, `verify`, `finish`, `abort` with JSON |
| `ail mcp` | ADR 0918 | The compiler's tools over MCP on stdio: check, test, ask, impact, verify, task |
| Sandbox of effects | ADR 0868 | A program declares what it may touch |

`ail serve --mcp` (serve a program's own `@tool` functions, ADR 0892) is deferred past 0.1.0.

## What is not shown

- Not yet measured: time or tokens an agent saves using these tools against plain `check` and `test` output. The `ail task` demo (`tools/agentbench/demo/run.sh`) records one session; it has not been run for publication.
- Not yet measured: whether agents use `context` and `verify --diff` unprompted.
- No comparison with the equivalent tooling for Rust (rust-analyzer, cargo JSON messages) or C (clang tooling). These exist; the claim is only that AIL's is designed in from the start, not that it is better.

## Example to come

Not yet measured: a recorded transcript of an agent resolving a real issue through `ail task`, with failures kept. Source: `tools/agentbench/demo/runs/STAMP/` once a run is published.
