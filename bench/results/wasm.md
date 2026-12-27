| GB/s (median of 7)           |     ascii |     latin |       cjk | box/mixed |     emoji |     dirty |
| simdutf8 + chars             |      0.66 |      0.65 |      0.92 |      0.69 |      0.80 |         - |
| std from_utf8 + chars        |      0.63 |      0.40 |      0.43 |      0.39 |      0.44 |         - |
| utf8_chunks + chars (C1)     |      0.34 |      0.36 |      0.45 |      0.38 |      0.45 |      0.39 |
| ours scalar slice fn         |      2.26 |      0.80 |      0.61 |      0.68 |      0.70 |         - |
| ours scalar lossy_into (C1)  |      2.26 |      0.80 |      0.61 |      0.68 |      0.70 |      0.78 |
| ours scalar Decoder pieces   |      8.60 |      0.80 |      0.61 |      0.68 |      0.70 |      0.29 |
| ours wasm slice fn           |      4.54 |      0.84 |      0.82 |      0.80 |      0.57 |         - |
| ours wasm lossy_into (C1)    |      4.54 |      0.84 |      0.82 |      0.79 |      0.57 |      0.62 |
| ours wasm Decoder pieces     |      7.28 |      0.84 |      0.82 |      0.79 |      0.57 |      0.26 |

## Validation only, 2026-12-27 (tree 172fd05 + wasm no-output validator)

Protocol: wasmtime 52.0.1, in-tree `utf32-bench` as a WASI 0.2 component
(`--no-default-features`, `RUSTFLAGS="-C target-feature=+simd128"`), pinned to
CPU 100 / NUMA node 3 on the AmpereOne host during a quiet window (node-3
average busy <5%, CPU 100 <10%, two consecutive samples; peer reservation
broadcast). Each process reports median of 7 per row; the table is the median
across 5 processes. Run-to-run spread is at most 0.94% on every validate row
except ASCII, where one process was an outlier (7.8% spread, median robust).
Raw logs: /tmp/wasm-bench-record/ (bench-run1..5, sweep-run1..3, monitor.log).
The conversion rows above predate this run; re-measured conversion rows from
the same processes are in the raw logs and differ from the older table
(environmental, conversion code unchanged by this commit).

| GB/s (median of 5 processes) |     ascii |     latin |       cjk | box/mixed |     emoji |
| ours scalar validate         |      8.59 |      1.22 |      0.52 |      1.48 |      1.06 |
| ours wasm validate           |     38.27 |      5.18 |      4.10 |      4.32 |      3.88 |
| ours dispatch validate       |     38.29 |      5.19 |      4.05 |      4.32 |      3.85 |
| std validate                 |      9.06 |      0.86 |      0.67 |      0.72 |      0.80 |
| simdutf8 validate            |     24.46 |      5.13 |      5.13 |      5.14 |      5.14 |

wasm over scalar: ASCII 4.46x, Latin 4.25x, CJK 7.88x, box/mixed 2.92x,
emoji 3.66x. Against std validate the wasm kernel wins every class
(4.2x-6.1x). Against simdutf8 validate it wins ASCII (1.56x), ties Latin,
and loses CJK (0.80x), box/mixed (0.84x) and emoji (0.75x).

Short-input and error-position sweep (external /tmp/wasm-validate-sweep
probe, same pinning, median of 3 processes, ABBA order alternation):

- Inputs below 64 bytes are the direct scalar call on both levels: 1.00x
  on every class, no regression.
- One-block inputs (64-96 B) are the transition zone: Latin/CJK/emoji/mixed
  win 2.2-6.6x, ASCII loses 2-8% (table setup costs more than the scalar
  ASCII skip saves at one block).
- Long valid inputs win 1.2x (ASCII, 128 B) to 14.0x (Latin, 64 KiB).
- Errors in the first block are slower: error at byte 0 costs 18.8 -> 32.7 ns
  (1.73x), at byte 63 23.5 -> 46.4 ns (1.97x), at byte 128 29.1 -> 36.2 ns
  (1.24x); the SIMD block runs before scalar resolves from its start.
- Errors at byte 1024 and 2047 are 2.4-2.9x faster, and truncated tails at
  the end of a 2 KiB input are 2.8-2.9x faster.
