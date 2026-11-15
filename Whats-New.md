# What's New

Highlights of v0.1.0, the first public release (2026-11-15). The full per-release list is the [changelog](https://github.com/kksimp/ail/blob/main/CHANGELOG.md); everything decided is in [docs/status.md](https://github.com/kksimp/ail/blob/main/docs/status.md) and the [ADR index](https://github.com/kksimp/ail/blob/main/docs/decisions/README.md).

## Language and runtime
- Rust bootstrap deleted; `ail` self-hosts from a published seed (ADR 0904, 0855). Apps moved to their own repositories (ADR 0908).
- Native `ref T`, `any Trait` over primitive types, `List[u8]`, `List[u16]`, `List[u32]` and `List[bytes]` (ADRs 0907, 0912), and `Grid[T]` flat 2-D lists (ADR 0937).
- Custom hashing: `impl Hash` names the fields that take part (ADR 0955).
- Native C calls on Windows (ADR 0980). Const generics with `int` parameters (ADR 0954, `gen.const.1-3`). Generators (ADR 0965) are deferred past 0.1.0.

## Speed and parallelism
- Automatic parallel loops, with a warning for unproven `par for` (ADR 0911), fork-join of independent calls (ADR 0914) and push-builder loops on the pool (ADR 0938).
- Struct scalar replacement, `match` jump tables, loop guards and vector kernels, per-thread allocation caches, parallel GC marking (ADRs 0923, 0936, 0939, 0941-0945). Two attempts were measured, gained nothing and were rejected (ADRs 0934, 0935).
- `try_recv`, `recv_for` and a `TaskGroup` field of a `unique` struct (ADR 0996).

## Standard library
- `std.net`: HTTP/2 over ALPN, proxies, single retry on a stale pooled connection (ADRs 0913, 0869, 0915). `std.hash` and `std.crypto`: in-house, constant-time, vector-checked (ADR 0959).
- `std.fs`: `scan`, `volume`, `read_range`, `trash` (ADRs 0927-0929, 0992). The IANA tz database ships with AIL, and Windows zones map to IANA names (ADRs 0924, 0972).
- `std.app`, `std.ui` and `std.gfx`: progress, hover, menus, translucent fills, a native file chooser, paste, edge-to-edge windows, pointer capture, gamepad input, the frame loop and shared-surface transport (ADRs 0930-0933, 0956, 0957, 0971, 0973, 0978-0985). `std.audio` with FLAC and Opus decode, WebM demuxing, and a VP9 decoder, all written in AIL (ADRs 0949, 0974, 0988-0990).
- `std.bigint`, `std.toml`, `ail new` (ADRs 0901-0903).

## Agent tooling
- `ail task` (ADR 0917), `ail mcp` (ADR 0918), `ail attach` with opt-in `--attach-input` (ADRs 0884, 0919), `ail replay --shrink` (ADR 0920) and probes (ADR 0921).
- `ail lsp` (ADR 0966), `ail sanitize` (ADR 0967) and `ail leak` (ADR 0969).
- `ail verify --diff` (ADR 0909) and `ail test --bundle-failure` (ADR 0910), both Accepted. Impact is field-level, and `ail diff` detects renames.
- Agent end-to-end benchmark, AIL vs C and Rust (ADR 0916): first run of 480 trials published on the [[Agent benchmark|Agent-Benchmark]] page. Completion was a tie; C and Rust needed fewer correction rounds and cost less.

## Going public
- [SECURITY.md](https://github.com/kksimp/ail/blob/main/SECURITY.md) and [CONTRIBUTING.md](https://github.com/kksimp/ail/blob/main/CONTRIBUTING.md) at the root; seed trust and release policy in ADR 0976 (Proposed until the designer approves the public release).

## Landed 2026-11-09
- Agent tooling: `ail context` (ADR 1020), `ail infer --contracts` (ADR 1023), `ail review` (ADR 1024), `ail test --fuzz` (ADR 1015) and `ail test --mutate` (ADR 1022), all on the gate.
- Systems: OS signals as a channel (ADR 1011), `epoll`/`kqueue` readiness for the HTTP server (ADR 1009), `pub export c fn` and `ail header` (ADR 0950).
- Docs: a [tutorial](https://github.com/kksimp/ail/blob/main/docs/tutorial.md), [packages](https://github.com/kksimp/ail/blob/main/docs/packages.md), [benchmarks](https://github.com/kksimp/ail/blob/main/docs/benchmarks.md) and the [changelog](https://github.com/kksimp/ail/blob/main/CHANGELOG.md).
- Security reports are public issues while the project is small ([SECURITY.md](https://github.com/kksimp/ail/blob/main/SECURITY.md)).
