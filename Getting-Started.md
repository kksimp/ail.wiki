# Getting Started

## Targets

Linux, Windows and macOS are all first-class. All targets are 64-bit and little-endian.

| | x86-64 (v3) | ARM64 (v8.2-A) |
|---|---|---|
| Linux | yes | yes |
| Windows | yes | experimental |
| macOS | not planned | yes |

x86-64 and ARM64 are developed in strict lockstep ([ADR 0008](https://github.com/kksimp/ail/blob/main/docs/decisions/0008-isa-priority-policy.md)). The compiler emits Windows ARM64 executables, but they have not been run on Windows ARM64 hardware and there is no seed for that host ([ADR 0968](https://github.com/kksimp/ail/blob/main/docs/decisions/0968-aarch64-windows-target.md)). Windows x86-64 is tested on the maintainer's machines before every release, and is the least exercised first-class target.

## Install and run a program

There is no installer: the repository is the toolchain. You need `bash`, `curl`, `git` and `shasum` or `sha256sum`; no C compiler, Python or package manager.

```sh
git clone --depth 1 https://github.com/kksimp/ail
cd ail
./ail run examples/hello.ail
```

On Windows (PowerShell 5.1 or later) use `.\ail.ps1 run examples\hello.ail`.

The first run downloads the published **seed** for your host (macOS ARM64, Linux x86-64, Linux ARM64 or Windows x86-64; no account needed), checks its SHA-256 against `tools/release/seeds.sha256` and refuses a mismatch, then builds the current compiler from source into `.native/`. Later runs rebuild only when `compiler/` or `std/` changes. Who builds seeds and how to check one yourself: [ADR 0976](https://github.com/kksimp/ail/blob/main/docs/decisions/0976-public-release-and-seed-trust.md). Built programs are cached (`AIL_CACHE_DIR`, else the user cache directory); delete it at any time. To remove AIL, delete the clone and the cache.

## Build a native executable

```sh
./ail build examples/hello.ail -o hello
./hello
```

`--target` picks another target (for example `aarch64-linux`; [native guide](https://github.com/kksimp/ail/blob/main/docs/design/native-guide.md)). Unchanged programs rebuild from a content-hash cache; `--no-cache` skips it.

## Start a project

```sh
./ail new myapp      # scaffold (ADR 0903)
./ail test           # run @test functions
./ail fmt --check .  # canonical layout
```

## Next

[[Language Tour]], then the [language card](https://github.com/kksimp/ail/blob/main/docs/language-card.md) (the whole language within an 8,000-token budget), the [quick reference](https://github.com/kksimp/ail/blob/main/docs/quick-reference.md) and the [examples](https://github.com/kksimp/ail/tree/main/examples) (each `NAME.ail` has its expected output in `NAME.out`).
