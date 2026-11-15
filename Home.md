# AIL

**AI-First Language** (pronounced "ale"), by Voltare. A native, garbage-collected, memory-safe systems language designed so that humans and AI agents are both first-class programmers. Source files use `.ail`.

```
fn main()
    print("Hello, world!")
```

> **[[Agent benchmark|Agent-Benchmark]]:** the same model, the same tasks and hidden tests, in AIL, C and Rust. First run (480 trials): AIL agents finished as many tasks as C and Rust agents, but needed more correction rounds and cost more; AIL's agent tools narrowed the gap without closing it.

## Goals

- Fast, efficient native code from a custom backend (no LLVM, no C emission).
- Maximum meaning per token: indentation blocks, no braces or semicolons, one canonical format.
- A compiler that answers structured questions: every diagnostic cites a spec rule ID, carries machine-applicable fixes, and every command takes `--budget N` to cap its output.
- Memory safety without lifetimes: mutable value semantics, `mut` marked at the call site, shared mutation only through `ref T`.

## Status (2026-11-15)

AIL is pre-1.0 and in **Stage 2: native self-hosting.** The compiler, checker, formatter and tools are written in AIL, and `ail` builds itself from a published seed. The Rust bootstrap is deleted ([ADR 0904](https://github.com/kksimp/ail/blob/main/docs/decisions/0904-rust-bootstrap-deleted.md)). The language and std still change; spec rule IDs are stable while the behaviour behind them may not be. Experimental or not yet built: Windows ARM64, GPU compute and NPUs. The TLS and cryptography are AIL's own and have had no third-party audit. Security problems are reported in the open, as a GitHub issue with the **Security report** template ([SECURITY.md](https://github.com/kksimp/ail/blob/main/SECURITY.md)).

The compiler, std and tools are written by AI agents under the direction of a human designer, who makes the serious design calls. There is no hosted CI: every test gate runs on the designer's own machines.

`v0.1.0`, the first public release, shipped on 2026-11-15, and 0.1.1 is in progress. See [[What's New|Whats-New]] for recent landings, the [changelog](https://github.com/kksimp/ail/blob/main/CHANGELOG.md) and [[Roadmap and Status]].

## Pages

- [[Agent benchmark|Agent-Benchmark]]: does AIL make agents better at engineering software? Results, method and weaknesses
- [[Getting Started]]: build and run your first program
- [Tutorial](https://github.com/kksimp/ail/blob/main/docs/tutorial.md): a first hour with AIL, in the repository
- [Packages](https://github.com/kksimp/ail/blob/main/docs/packages.md): `ail.pkg`, dependencies, `ail.lock`
- [Benchmarks](https://github.com/kksimp/ail/blob/main/docs/benchmarks.md): AIL against C and Python, with commands
- [[Language Tour]]: the language in a page
- [[Command Line Reference]]: every `ail` command
- [[Tools for AI Agents]]: `ail ask`, `ail task`, `ail mcp`, `ail lsp`, `ail attach`, `verify --diff`
- [[Performance and Concurrency]]: native code, automatic parallelism, SIMD tensors
- [[Networking]]: `std.net` with HTTP/2, proxies and a readiness-based server
- [[What's New|Whats-New]]
- [[Roadmap and Status]]
- [[Contributing]]

## Licence

Apache License 2.0 with a Runtime Library Exception. The toolchain, sources and docs are Apache-2.0; code the toolchain embeds into the programs you compile carries no attribution requirement ([ADR 0510](https://github.com/kksimp/ail/blob/main/docs/decisions/0510-licence-apache-2-with-runtime-exception.md)). The wiki describes the language repository only.
