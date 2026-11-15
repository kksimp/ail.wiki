# Constrained and verifiable AI-generated software

The interest for teams who must accept machine-written code: how much can be checked by the toolchain before a human reads it.

## Language-level constraints (spec rules cited in the repo)

- Memory safe with a garbage collector; a fault traps, it does not corrupt ([vision](https://github.com/kksimp/ail/blob/main/docs/vision.md)).
- Mutable value semantics: `mut` marked at call sites, borrows are second-class, shared mutation only through `ref T` (ADRs 0060-0063).
- Safe code is data-race-free; tasks are scope-bound and handles must be waited (ADRs 0025, 0095-0096).
- Declared effects, checked, and a capability sandbox (ADR 0868).
- Contracts with runtime checks (ADR 0211); property tests with seeds and shrinking (ADR 0199); deterministic task scheduler (ADR 0186); record and replay (ADR 0398).
- Every implemented behavior cites a spec rule ID in code and diagnostics; `tools/rules-audit.sh` audits that.

## Change-level evidence

`ail verify --diff` ([ADR 0909](https://github.com/kksimp/ail/blob/main/docs/decisions/0909-ail-verify-diff.md)) answers, for a change: what the checker proved, which affected tests ran, what stayed unverified, and what failed. "Unverified" is the point: it stops "no error printed" being read as "done".

## What is not shown

- Not yet measured: a measured count of defects AIL catches at check or test time that the same agent leaves in C, Rust or Python. This is the reliability half of the [agent benchmark](https://github.com/kksimp/ail/blob/main/docs/decisions/0916-agent-end-to-end-benchmark.md).
- Not yet measured: any formal assurance. AIL has no formal verification; `crypto-assurance.md` in `docs/design/` states what is and is not assured for the in-house crypto.
- Rust is also memory safe and has a strong checker; AIL's claim is about agent workflow and cost, not that Rust is unsafe. Comparison pending.
- Enterprise adoption, audit acceptance or certification: not claimed, nothing to cite.
