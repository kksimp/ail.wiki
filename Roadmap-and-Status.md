# Roadmap and Status

| Stage | Goal | State |
|---|---|---|
| 1 | Specification and core design | Core done (ADR 0086); remaining topics continue |
| 2 | Native self-hosting: compiler, checker and tools in AIL, built from a published seed (the Rust bootstrap is deleted, ADR 0904) | **Done for v0.1.0** |
| 3 | Front end in AIL, agreeing with the former reference on the whole corpus | Done |
| 4 | Optimising native backend, all Tier 1 targets | Done for v0.1.0: macOS ARM64, Linux x86-64 and Windows x86-64 (PE); Linux ARM64 checked under emulation only; Windows ARM64 experimental (ADR 0968) |
| 5-6 | Custom runtime and GC; optimizer maturation, measured on the [benchmark suite](https://github.com/kksimp/ail/blob/main/docs/benchmarks.md) | Runtime and GC done for 0.1.0; optimizer ongoing |
| 8-9 | Complete AI semantic interface, profiling and debugging tools | Ongoing |

v0.1.0 is the first public release; seed trust and release policy are in [ADR 0976](https://github.com/kksimp/ail/blob/main/docs/decisions/0976-public-release-and-seed-trust.md). Experimental or not yet built: Windows ARM64, GPU compute (`std.gfx`, ADR 0958) and NPUs.

Authoritative documents: [roadmap](https://github.com/kksimp/ail/blob/main/docs/roadmap.md), [status](https://github.com/kksimp/ail/blob/main/docs/status.md), [open questions](https://github.com/kksimp/ail/blob/main/docs/open-questions.md).

## How decisions are made

Every design decision is an [ADR](https://github.com/kksimp/ail/tree/main/docs/decisions). Routine choices are ranked by token usage, then AI understanding, then human readability, then speed. Syntax choices are backed by measurements.
