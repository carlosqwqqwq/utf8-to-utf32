| GB/s (median of 7)           |     ascii |     latin |       cjk | box/mixed |     emoji |     dirty |
| simdutf C++ (strict)         |      1.29 |      0.28 |      0.37 |      0.30 |      0.27 |         - |
| simdutf8 + chars             |      0.14 |      0.09 |      0.11 |      0.09 |      0.10 |         - |
| std from_utf8 + chars        |      0.14 |      0.09 |      0.11 |      0.09 |      0.10 |         - |
| utf8_chunks + chars (C1)     |      0.08 |      0.09 |      0.10 |      0.09 |      0.10 |      0.07 |
| ours scalar slice fn         |      0.39 |      0.09 |      0.11 |      0.08 |      0.09 |         - |
| ours scalar lossy_into (C1)  |      0.39 |      0.09 |      0.11 |      0.08 |      0.09 |      0.08 |
| ours scalar Decoder pieces   |      0.70 |      0.09 |      0.11 |      0.08 |      0.09 |      0.05 |
| ours rvv slice fn            |      1.30 |      0.20 |      0.20 |      0.19 |      0.19 |         - |
| ours rvv lossy_into (C1)     |      1.29 |      0.20 |      0.20 |      0.19 |      0.21 |      0.08 |
| ours rvv Decoder pieces      |      2.59 |      0.21 |      0.20 |      0.20 |      0.21 |      0.03 |

## Validation only, 2026-12-27 (tree c01d6ba + RVV no-output validator)

Protocol: f3_4 (Spacemit X60), nightly 1.102, LTO release,
`CXXFLAGS="-march=rv64gcv" cargo +nightly build --release -p utf32-bench
--features utf8-to-utf32/rvv`, pinned to core 7, base and patched binaries
alternated in two ABBA blocks (four processes per side, each reporting
median of 7 per row; table is the median across processes). Raw logs:
/tmp/rvv-bench/ on the host (base-a1..b2, patched-a1..b2, rvv-sweep-1..3).
The patched binary predates the 35-byte direct-scalar threshold, which only
affects inputs below 35 bytes; the ~1 MB rows are unchanged by it, and
conformance 7/7 plus exhaustive 2/2 were re-run green on hardware after the
threshold. A final re-run with the threshold binary (tree 51d2b08) on
2026-12-27 confirmed this: two processes pinned to core 7 gave `ours rvv
validate` 2.51/0.40/0.39/0.39/0.38 GB/s (ascii/latin/cjk/box/emoji) with
run-to-run drift at or below 0.02 GB/s on every row, matching the table
above within noise. Raw logs: /tmp/rvv-final/ on the host (bench-final-1..2,
sweep-1..3).

| GB/s (median of 4 processes) |     ascii |     latin |       cjk | box/mixed |     emoji |
| ours scalar validate         |      0.64 |      0.16 |      0.08 |      0.19 |      0.17 |
| ours rvv validate            |      2.52 |      0.40 |      0.39 |      0.39 |      0.39 |
| ours dispatch validate       |      2.52 |      0.40 |      0.39 |      0.39 |      0.39 |
| std validate                 |      2.16 |      0.21 |      0.20 |      0.20 |      0.23 |
| simdutf C++ validate         |      4.84 |      0.98 |      0.98 |      0.98 |      0.98 |

rvv over scalar: ASCII 3.94x, Latin 2.50x, CJK 4.88x, box/mixed 2.05x,
emoji 2.26x. Wins over std validate on every class (1.2x-2.0x). simdutf's
RVV backend stays ahead at pure validation (rvv validate is 0.40x-0.52x of
simdutf C++ validate). Conversion guardrails between base and patched
binaries are within 0.8% on every row. Process-to-process drift reached
~15% on the std/simdutf8 validate rows between the base and patched run
groups; the 2x-5x validate ratios are far above that noise.

Short-input and error-position sweep (external /tmp/rvv-validate-sweep
probe, same pinning, median of 3 processes, ABBA order alternation;
pre-threshold rows in /tmp/rvv-bench/rvv-sweep-1..3, post-threshold
re-run 2026-12-27 in /tmp/rvv-final/sweep-1..3):

- Below 35 bytes the threshold makes both levels the direct scalar call;
  before it, inputs of 8-32 bytes paid the table setup and lost
  0.59x-0.93x (ascii len=8: 62.5 -> 104.4 ns, mixed len=8: 61.3 -> 103.8 ns).
  The post-threshold re-run measured 0.87x-0.98x on those rows (ascii
  len=8: 63.4 -> 72.4 ns), a constant ~8-10 ns that is not the kernel:
  `validate_with` checks `level.is_supported()` before returning the
  direct scalar call, and `riscv64::supported()` re-reads vlmax through
  `vlen_bytes()` on every call. The default `validate()` path has no
  level check in its guard and is at parity by construction. Caching
  `supported()` in a static removed ~5-6 ns of that per call: the
  post-caching sweep (2026-12-27, same pinning, raw logs /tmp/rvv-cache/
  on the host) measured 0.95x-1.00x on the sub-35-byte rows (ascii
  len=8: 72.4 -> 67.5 ns) and parity at 63-65 bytes; the remaining ~3 ns
  is the cached atomic load plus branch in the support check itself.
- 35-96 byte inputs win 1.4x-3.5x on non-ASCII classes; one-block ASCII
  loses a few percent to table setup (len=64: 145.0 -> 151.6 ns).
- Long valid inputs win 3.0x (ascii 1 KiB) to 6.8x (latin 64 KiB).
- Errors in the first block cost 1.3x-2.6x: byte 0: 77.5 -> 202.7 ns,
  byte 63: 161.5 -> 291.5 ns, byte 128: 267.9 -> 252.7 ns (break-even).
- Errors at byte 1024 and 2047 are 2.7x-3.2x faster; truncated tails at
  the end of a 2 KiB input are 3.2x faster.
