# Performance and Concurrency

AIL compiles to fast, efficient native code. The native backend, written in AIL, targets x86-64 and ARM64 with its own encoder and linker (no LLVM, no external assembler).

## Native optimisations

Bounds-check elimination, inlining, load forwarding, scalar replacement of structs (ADR 0923), jump tables for `match` (ADR 0939), data-range loop guards and vector kernels for loop nests and escape-time loops (ADRs 0941, 0942, 0945), per-thread allocation caches and parallel GC marking on large heaps (ADRs 0943, 0944), string-keyed map caches (ADR 0936), and more, with instruction counts for each change recorded in the [status log](https://github.com/kksimp/ail/blob/main/docs/status.md). Design notes on where the time goes are in [native-performance.md](https://github.com/kksimp/ail/blob/main/docs/design/native-performance.md); larger programs (a VM, an LZ compressor, matmul, a ray tracer) are in `tools/perfbench/big`.

## Automatic parallelism

- **Parallel loops by default (ADR 0911):** native code runs loops the checker proves independent in parallel, past a work threshold.
- **Warning for `par for`:** `par for` on a loop that is not proved independent warns (`par for` forces one the checker cannot prove).
- **Fork-join of independent calls (ADR 0914, `conc.par.15`):** independent pure calls in a straight-line block run in parallel when each is worth it; results and traps match sequential execution. `fib(35)` runs 2.6x faster on 3 cores.
- `AIL_PARALLEL=0`, `AIL_DETERMINISTIC=1` or `--deterministic` use the sequential clone, so runs are reproducible.
- Push-builder loops run on the pool too (ADR 0938), and `try_recv`/`recv_for` give channels non-blocking and timed receives (ADR 0996).
- Parallel comprehension: `[f(x) par for x in xs]`.

## Tensors

`Tensor` and packed `Tensor[f32]` (ADR 0875) with broadcasting, `matmul`, activations and `softmax`. Kernels use SIMD (AVX on x86-64, NEON on ARM64) and then all cores, automatically; deterministic runs stay bit-identical (ADR 0876). Use `a.matmul(b)` rather than hand-written triple loops.

## Measured, not promised

Some optimisations were measured, found to gain nothing and rejected rather than merged (ADRs 0934, 0935). The measured numbers, against C, Rust, Go and Python on Linux, macOS and Windows, are on the [benchmarks page](https://github.com/kksimp/ail/blob/main/docs/benchmarks.md), with the commands that reproduce them; this wiki does not summarise them. Tools: `ail sanitize` checks that results do not depend on the thread schedule, and `ail leak` reports GC heap growth by kind and by root.
