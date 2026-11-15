# Command Line Reference

```sh
ail run [ARGS...] FILE.ail     # check, then run natively (DIR runs a package)
ail build FILE.ail [-o OUT]    # native executable (--target T, --no-cache)
ail check [--json] FILE|DIR    # diagnostics, each with a rule ID and fixes
ail test [--json] FILE.ail     # @test functions, property and doc tests
ail fmt [--check] FILE.ail     # the one canonical layout
ail fix [--dry-run] FILE.ail   # apply the fixes diagnostics carry
ail explain [RULE]             # a rule's meaning, ADRs and an example
ail api [--json|--text|--card] FILE   # declarations and docs without bodies
ail effects FILE.ail           # what each function may do
ail edit FILE.ail < EDITS      # change code by declaration name, then fmt, check, test
ail diff OLD NEW               # what changed, by meaning
ail new NAME                   # project scaffold
ail ask FILE QUESTION...       # query the program (see Tools for AI Agents)
ail task start|status|verify|finish
ail mcp                        # the compiler's tools as an MCP server on stdio
ail lsp                        # a language server on stdio for any editor
ail attach                     # read a running std.app program
ail sanitize FILE              # report results that differ between thread schedules
ail leak FILE                  # GC leak report: growth by kind and the roots that hold it
```

Any command accepts `--budget N` (about N tokens, most severe first) and `--from K` to continue. The quick reference lists every command and flag: [quick-reference.md](https://github.com/kksimp/ail/blob/main/docs/quick-reference.md#running-programs).

## Debugging and replay

- `ail run --trace`, `--watch NAME`, `--values`, `--max-steps N`, `--no-contracts`
- `ail run --at FILE:LINE --show a,b` prints chosen values each time a line runs (probes, ADR 0921)
- `ail run --record R.json` and `--replay R.json` (also for `ail test`); every captured call, child streams and `std.net` included; `ail replay --shrink` reduces a failing recording
- `ail test --coverage`, `--trace`, `--affected --since REV`, `--bundle-failure`, `--contracts` (fuzz every `requires`/`ensures`)
- `ail run --deterministic` with `--seed`, and `AIL_PARALLEL=0` for sequential runs
- `AIL_INSTRUMENT=lines|calls` for instrumented native builds

See [[Tools for AI Agents]] for `ask`, `task`, `mcp`, `lsp`, `attach` and `verify`.
