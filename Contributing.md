# Contributing

Read [AGENTS.md](https://github.com/kksimp/ail/blob/main/AGENTS.md) and [CONTRIBUTING.md](https://github.com/kksimp/ail/blob/main/CONTRIBUTING.md) first; they are the operating manual for people and AI agents alike. Security problems are reported in the open as an issue with the **Security report** template; see [SECURITY.md](https://github.com/kksimp/ail/blob/main/SECURITY.md).

- `main` is the only long-lived branch. Work on a short-lived branch, one change per branch, and open a pull request against `main`. Keep it small.
- **No hosted CI** ([ADR 0842](https://github.com/kksimp/ail/blob/main/docs/decisions/0842-mac-first-gate.md)). Before you open the PR run `tools/gate/ready-check.sh` (the last line must be `READY-CHECK GREEN`) and your own changed programs. Maintainers run the full gate on their own machines (macOS ARM64, Linux, and Windows before each release, [ADR 0925](https://github.com/kksimp/ail/blob/main/docs/decisions/0925-windows-release-gate.md)), so a PR waits for the next batch.
- Every implemented behaviour cites its spec rule ID in code and diagnostics. New language or std behaviour needs a spec rule with an example in [docs/spec](https://github.com/kksimp/ail/blob/main/docs/spec/README.md).
- A design decision needs an ADR with its rejected alternatives. Maintainers allocate ADR numbers, so ask in an issue first. A new term goes in the glossary.
- Native only ([ADR 0865](https://github.com/kksimp/ail/blob/main/docs/decisions/0865-no-double-work.md)): there is no interpreter and no Rust. Checker changes go in `compiler/check/` only. Native features live in their own `compiler/mir/lower_*.ail` file ([ADR 0823](https://github.com/kksimp/ail/blob/main/docs/decisions/0823-lower-ail-feature-files.md)).
- No LLVM or other external backend, ever ([ADR 0010](https://github.com/kksimp/ail/blob/main/docs/decisions/0010-no-llvm-backend.md)).
- AI-written pull requests are normal here; a person answers for each one, and the description says what was actually run.
- Licence: Apache 2.0 with a Runtime Library Exception; contributions must be compatible, and never put a model name in a committed file.

Apps built on AIL live in their own repositories; this repository is the language only ([ADR 0908](https://github.com/kksimp/ail/blob/main/docs/decisions/0908-apps-in-their-own-repositories.md)).
