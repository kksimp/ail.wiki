# Tools for AI Agents

AIL treats agents as first-class users: structured output, small answers, and protocols for making one change safely.

## `ail ask`

Query the program instead of grepping it: who writes or reads a field, what calls a function, which effects reach it, who uses a type, which tests a change affects.

```sh
ail ask FILE who writes field total
ail ask FILE what calls area
```

## `ail task` (ADR 0917)

One change at a time with a recorded base revision.

```sh
ail task start FILE GOAL...   # records the base
ail task status               # impact since the base
ail task verify               # check, then affected tests
ail task finish               # refuses unless the last verify was green
```

Every answer ends with `next`, the one command to run after it. `--json` gives the same fields.

## `ail mcp` (ADR 0918)

The compiler's tools (check, test, ask, impact, task) as an MCP server on stdio, so any MCP client can use them without shell parsing.

## `ail verify --diff` (ADR 0909)

Also runs inside `ail task verify` and as an MCP tool. Impact analysis is field-level. Compares a change with a revision and prints four parts: what was **proved**, what was **tested**, what stays **unverified**, and **failures** (a test that also fails at the base is marked old). It replaces "no error printed" with evidence.

## `ail lsp` (ADR 0966)

A language server on stdio for any editor: diagnostics with rule IDs as codes, hover, definition, references, symbols, completion, rename and quick fixes, from `ail check --json` and `ail api`.

## Probes and sanitizers

`ail run --at FILE:LINE --show a,b` prints chosen values each time a line runs, natively and over `--replay` (ADR 0921). `ail sanitize FILE` runs on fixed and seeded random schedules and reports any run whose result differs (ADR 0967). `ail leak FILE` reports GC heap growth by kind and the roots that hold it (ADR 0969). `ail test --contracts` fuzzes every `requires`/`ensures` and reports the smallest failing input.

## `ail replay --shrink` (ADR 0920)

Reduces a recorded run (`ail run --record`) to a smaller one that still fails.

## `ail test --bundle-failure` (ADR 0910)

Writes one file that reproduces a failing test, for handing to another agent or a bug report.

## `ail attach` (ADR 0884, input: ADR 0919)

Read a running graphical (`std.app`) program: `@observe` fields, the screen model (items, roles, queries within a token budget) and heap.

```sh
ail attach                                   # list running programs
ail attach screen role=button budget=200
```

Attach is read-only. Sending input to a running program is separate: it is **opt-in** with `--attach-input` and local only (ADR 0919).

## Agent benchmark (ADR 0916, still Proposed)

A harness where the same model builds and fixes software in AIL and in C, with logged debug rounds and oracle-generated cases, to measure whether the language design pays off for agents. Status: the harness is `tools/agentbench` on `main`; results are not published yet.

## Typed holes

`todo` and `uhwhatnow?` let an agent leave code unwritten; the checker lists what fits in scope, best first, each with a fix.
