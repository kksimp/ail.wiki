# Language Tour

A short orientation. The authoritative sources are the [specification](https://github.com/kksimp/ail/tree/main/docs/spec) (rule IDs) and the [language card](https://github.com/kksimp/ail/blob/main/docs/language-card.md).

```
enum Grade
    A
    B
    F

struct Student
    name str
    score int

fn Student.grade(self) Grade
    if self.score >= 90
        A
    elif self.score >= 70
        B
    else
        F

fn main()
    students := [Student(name: "Ada", score: 95), Student(name: "Grace", score: 67)]
    mut total := 0
    for s in students
        print("{s.name}: {s.score}")
        total += s.score
    print("average: {total / students.len()}")
```

## The essentials

- **Layout:** blocks are exactly 4 spaces, no tabs, braces or `;`. `#` comments, `##` doc comments.
- **Bindings:** `x := 1` is immutable, `mut n := 0` is mutable.
- **Functions:** `fn add(a int, b int) int` with the last expression as the result. `requires`, `ensures`, `old(e)` and struct `invariant` give contracts.
- **Types:** structs, enums with data, traits and `impl`, generics with bounds, `any Trait` values, `T?` optionals, `T ! E` results with `?` and `else`.
- **Ownership:** values are independent copies; `mut` is marked at the call site; borrows are second-class (no lifetimes); `ref T` for shared mutation; `unique`, `move` and `defer` for resources.
- **Concurrency:** colorless tasks (no async/await), scope-bound, with unique handles that must be waited; channels; `Atomic`; `par for`; `try_recv` and `recv_for` on channels.
- **Modules:** a directory is a module, `pub` exports, `use a.b` imports with qualified access.
- **Typed holes:** `todo` and `uhwhatnow?` mark unwritten code; the checker ranks what fits.
- **Standard library:** `fs`, `env`, `io`, `path`, `proc`, `time` (with `date` and `tz`), `random`, `json`, `toml`, `csv`, `regex`, `bigint`, `hash` and `crypto` (in-house), `compress`, `net` (HTTP and TLS), `args`, `log`, `tensor`, and `app`, `ui` and `gfx` for graphical programs; `audio`, `media` and `video` decode sound and video in AIL. Standard modules are in scope without `use`.
- **Native `List[bytes]`, `List[u8]`, `List[u16]`, `List[u32]`** hold their natural element widths.
- **Also:** `Grid[T]` flat 2-D lists (ADR 0937); const generics (`struct Vec[T, N int]`, ADR 0954) and generators (`yield` in a `Seq[T]` function, ADR 0965) are proposed.

Every behaviour cites a rule ID (for example `std.net.31`); `ail explain RULE` prints its meaning, ADRs and an example.
