# powerpc64: the VSX kernel

`src/powerpc64.rs` holds one kernel, `vsx_impl`. It is gated behind the `vsx`
Cargo feature and needs a nightly toolchain (`stdarch_powerpc`,
`powerpc_target_feature` and, with `std`, `stdarch_powerpc_feature_detection`).
Default stable builds do not compile it. The kernel enables `power9-vector`,
so `vec_xl`/`vec_xst` lower to `lxv`/`stxv` instead of POWER8's `lxvd2x`/
`stxvd2x`. `Level::Vsx::is_supported()` checks `is_powerpc_feature_detected!("power9")`
with `std`, or `cfg!(target_feature = "power9-vector")` without it, so POWER8
falls back to scalar.

The design mirrors the [NEON kernel](aarch64.md): 64-byte blocks that start on
a character boundary, Keiser–Lemire lookup validation, one 64-bit lead mask,
byte-domain decoding and table-driven compaction. stdarch exposes no
`movemask` intrinsic for PowerPC, so the 16-bit masks come from a SWAR
multiply on the compare bytes.

## Overview

The loop runs while `i + 80 <= len`: 64 bytes for the block and 16 for the
decoders' shifted loads. Anything shorter goes to the scalar tail.

1. An all-ASCII block is widened with four `vec_perm` tables, four bytes to four
   u32 lanes each.
2. Otherwise each 16-byte vector is validated against its predecessor with
   three `vec_perm` table lookups, plus two more lookups and two saturating
   subtracts when the block has a byte `>= 0xE0`). The lead mask is built by
   comparing the block as signed bytes: `0x80..=0xBF` is `-128..=-65`, so one
   `vec_cmpgt` against `-64` marks continuations.
3. A character cut by the end of the block shortens the advance to 63, 62 or
   61 bytes, decided from the last three bytes. The next block starts at its
   lead.
4. Quarters without a byte `>= 0xF0` decode in the byte domain: high and low
   bytes of every candidate code point, then two `vec_perm` interleaves and a
   mask-indexed compaction straight into u32 lanes. Quarters with 4-byte leads
   add a third byte and compact four positions at a time.
5. A failing block decodes the valid prefix, then `scalar::run`/`step` resolve
   one character and cover a growing stretch (32 bytes, doubled per consecutive
   failing block, capped at 1 KiB) before SIMD retries.

## Masks without movemask

`vec_cmpgt` leaves 0x00 or 0xFF in each byte. AND with 0x80 leaves byte `k` as
0 or 0x80, i.e. bit `7 + 8k` of the 64-bit word. Reading the two halves
little-endian and multiplying each by `0x0002040810204081` moves that bit into
bit `k` of the top byte. Two multiplies produce one 16-bit mask per vector;
four vectors give the 64-bit lead mask.

## Measured behaviour

Measured on `sol`, a POWER9 ppc64le machine, with Rust 1.102 nightly, LTO
release and the `vsx` feature. Each figure is GB/s of UTF-8 input, the median
of 7 runs of about 1 MB. The full table, including the other implementations,
is in `bench/results/ppc64.md`; it was produced with
`cargo +nightly run --release -p utf32-bench --features utf8-to-utf32/vsx`.

| GB/s | ascii | latin | cjk | box | emoji |
|---|---|---|---|---|---|
| scalar | 2.01 | 0.65 | 0.54 | 0.34 | 0.38 |
| VSX | 5.56 | 0.78 | 0.79 | 0.70 | 0.61 |

The scalar rows are noisier than the VSX rows between runs on this machine.
VSX wins on every input class here, from 1.20x on Latin to 2.8x on ASCII. Three
changes got it there. The first version of `decode_wide` interleaved and
compacted in two separate `vec_perm` stages (10 permutes per quarter) and ran
emoji at 0.24 GB/s, below scalar; folding both into one mask-indexed table
(6 permutes) raised it to 0.48. Enabling the POWER9 vector instructions then
raised ASCII from 3.33 to 5.56 and emoji to 0.61. The four validation results
are also OR-ed before a single `vec_any_ne`, which removes three compare-records
per block.

On P9, `vperm` and `vbpermq` are 3-cycle PM operations with only two PM units
per chip. Using `vbpermq` for the movemask would add two internal nightly
features (`link_llvm_intrinsics`, `simd_ffi`), so the SWAR multiply stays.

Three lookups per 16 bytes is the floor for a 128-bit shuffle: one permute has
a single index per lane, so it can read either 16-byte table but not combine
two independent nibble lookups in the same lane, and a 256-byte table needs at
least eight permutes. A compare-based replacement for one table was correct but
slower (latin 0.80 to 0.64 GB/s, `utf32-bench`, median of 7, `sol`).

![GB/s by implementation and input type on POWER9](../performance-ppc64.svg)

## Validation only (2026-12-27)

`validate_vsx` reuses the block checks without output: the same three
`vec_perm` lookups per 16 bytes, the OR-before-`vec_any_ne` error test and
the 63/62/61-byte advance cut, with no lead mask, no decode and no SWAR
movemask. The ASCII fast path ORs the four vectors first (`all_below` on
the OR is exact at the 0x80 threshold) and the `>= 0xE0` test compares
each vector against 0xDF and ORs the masks, so each costs one
compare-record instead of four. A bad block returns
`scalar::validate_from(src, i)` from the block boundary; inputs below 64
bytes take the direct scalar call.

Measured on `sol` with Rust 1.102 nightly, LTO release and the `vsx`
feature, pinned to CPU 12 (core 3, SMT siblings idle), median of 3
processes, each reporting median of 7 per row. Raw logs: `/tmp/vsx-results/`
on the host (`vsx-bench-1..3`, `vsx-sweep-1..3`).

| GB/s | ascii | latin | cjk | box/mixed | emoji |
|---|---|---|---|---|---|
| ours scalar validate | 9.47 | 0.65 | 0.31 | 0.83 | 0.79 |
| ours vsx validate | 25.81 | 2.89 | 2.20 | 2.28 | 2.23 |
| std validate | 17.49 | 0.58 | 0.55 | 0.51 | 0.62 |
| simdutf C++ validate | 17.78 | 2.45 | 2.45 | 2.45 | 2.45 |

2.7x-7.1x over scalar validate and wins over std validate on every class
(1.5x ASCII to 5.0x Latin). Against simdutf C++ validate: ASCII 1.45x and
Latin 1.18x wins, CJK/box/emoji 0.90x-0.93x. simdutf8 has no POWER
backend, so its validate rows match std on this machine. Run-to-run drift
was at or below 0.04 GB/s on every row.

Short-input and error-position sweep (external probe, same pinning,
median of 3 processes, ABBA order):

- Below 64 bytes both levels take the direct scalar call; measured
  0.95x-1.00x, the ~1 ns residual being the std feature-detect load in
  `validate_with`'s `is_supported()` guard (ascii len=8: 18.0 -> 19.0 ns).
- From 64 bytes non-ASCII wins immediately (latin len=64: 8.8x, cjk 5.6x,
  emoji 4.2x); one-block ASCII is parity within the table-setup tax
  (len=65: 0.90x, len=96: 1.03x) and wins from 128 bytes (1.4x).
- Long valid inputs win 2.4x (ascii 1 KiB) to 14.3x (latin 64 KiB).
- Errors in the first block cost 2.0x-2.7x (byte 0: 22.6 -> 45.7 ns,
  byte 63: 26.3 -> 70.6 ns); break-even sits between bytes 128 and 1024;
  errors at byte 1024+ and truncated tails are 1.6x-2.0x faster. The same
  tradeoff as the wasm and RVV validators, with smaller late-error wins
  because scalar validate is much faster on this machine (9.47 GB/s
  ASCII).

An early-error prologue was measured and rejected (2026-12-27, same
machine, sweep probe, median of 3 processes): resolving the first K bytes
with the scalar decoder before SIMD setup removes the first-block penalty
for errors inside the window (error at byte 0: 0.49x -> 1.18x of scalar
with K=16) but taxes every clean call. With K=16 the tax halves short
clean ASCII (len=64: 1.00x -> 0.50x with a per-character walk, 0.70x with
a bounded SWAR ASCII skip) and cuts short non-ASCII wins by half or more
(latin len=64: 8.76x -> 5.73x per-character, 2.54x with the SWAR skip);
every clean row a smaller K=4 window touched still lost against the
baseline. The penalty being mitigated is bounded (~23 ns here) and paid
only when the error sits in the first block, while the tax is paid on
every call, so the kernels keep the committed shape. Retrying needs a
fresh measurement that shows the tax below noise on clean input.

## Why the Decoder regresses on error-dense input

On the `bench/` dirty input the VSX `Decoder` runs at 0.10 GB/s against scalar's
0.18 (same machine and method as the table above). An instrumented run over
that input counted 60,000 kernel entries for 30,000 errors: the `Decoder`
starts a fresh 16 KiB window after every error and the kernel stops at the
first bad byte, so each entry validates only the first 64-byte block.

For that block the kernel does four unaligned loads, up to four validation
calls (three `vec_perm` lookups each, plus two shifts and two saturating
subtracts when a byte is `>= 0xE0`), builds the lead mask with the SWAR
multiply, decodes the valid prefix, and only then calls `scalar::run` to
resolve one character. The scalar kernel goes straight to `decode_one`.

This is the same tradeoff NEON makes on dirty input (0.38 against scalar's
0.46 on its machine), not a VSX-specific bug.

The backoff in the error path does not help here. It runs only after
`scalar::step` returns, and `step` returns the error immediately in
`Mode::Strict`, which is what the `Decoder` uses. It pays off in the lossy
modes, where it lets SIMD skip a stretch after an isolated error.

Two changes were considered and not made. Checking the first byte with
`scalar::decode_one` before SIMD validation would skip this setup when the
window starts on an error, but adds a scalar check to every clean block and
needs a measurement on clean text first.

Letting the `Decoder` consume lossy kernel output, or adding a kernel mode
that returns all pieces of a window in one call, would remove the restarts,
but both change the kernel contract and need an explicit design decision.

The ASCII `Decoder`, by contrast, is faster than scalar (13.44 against 10.45)
after moving the whole-vector ASCII test ahead of the SWAR movemask in
`ascii_len_vsx` and enabling the POWER9 instructions.

## Correctness

`tests/conformance.rs` runs every supported level, so VSX is checked against
`core::str::from_utf8` and `utf8_chunks` on random and structured inputs with
block-boundary sweeps. `tests/exhaustive.rs` also runs every level. Its
buffers are 96 bytes, so the `i + 80 <= len` loop runs and the lookup tables
are checked, not only the scalar tail. Run
`cargo +nightly test --release --features vsx` on a POWER9 machine after a
change to the validator, the tables or a decode path.
