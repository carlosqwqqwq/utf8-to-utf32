| GB/s (median of 7)           |     ascii |     latin |       cjk | box/mixed |     emoji |     dirty |
| simdutf C++ (strict)         |      4.03 |      0.45 |      0.71 |      0.38 |      0.36 |         - |
| simdutf8 + chars             |      0.75 |      0.30 |      0.37 |      0.33 |      0.41 |         - |
| std from_utf8 + chars        |      0.76 |      0.31 |      0.40 |      0.34 |      0.42 |         - |
| utf8_chunks + chars (C1)     |      0.14 |      0.17 |      0.29 |      0.18 |      0.22 |      0.20 |
| ours scalar slice fn         |      2.01 |      0.65 |      0.54 |      0.34 |      0.38 |         - |
| ours scalar lossy_into (C1)  |      2.01 |      0.63 |      0.54 |      0.34 |      0.39 |      0.33 |
| ours scalar Decoder pieces   |     10.45 |      0.60 |      0.54 |      0.34 |      0.39 |      0.18 |
| ours vsx slice fn            |      5.56 |      0.78 |      0.79 |      0.70 |      0.61 |         - |
| ours vsx lossy_into (C1)     |      5.58 |      0.78 |      0.78 |      0.71 |      0.59 |      0.37 |
| ours vsx Decoder pieces      |     13.44 |      0.77 |      0.77 |      0.70 |      0.59 |      0.10 |

## Validation only, 2026-12-27 (tree 51d2b08 + VSX no-output validator)

Protocol: sol (POWER9 ppc64le), nightly 1.102, LTO release,
`cargo +nightly build --release -p utf32-bench --features utf8-to-utf32/vsx`,
pinned to CPU 12, three processes (each reporting median of 7 per row;
table is the median across processes). Raw logs: /tmp/vsx-results/ on the
host (vsx-bench-1..3, vsx-sweep-1..3). Conversion rows are unchanged from
the table above within noise (VSX rows within 3%; the scalar rows are as
noisy between runs as docs/architecture/ppc64.md notes).

| GB/s (median of 3 processes) |     ascii |     latin |       cjk | box/mixed |     emoji |
| ours scalar validate         |      9.47 |      0.65 |      0.31 |      0.83 |      0.79 |
| ours vsx validate            |     25.81 |      2.89 |      2.20 |      2.28 |      2.23 |
| ours dispatch validate       |     25.83 |      2.89 |      2.20 |      2.28 |      2.23 |
| std validate                 |     17.49 |      0.58 |      0.55 |      0.51 |      0.62 |
| simdutf8 validate            |     17.50 |      0.58 |      0.55 |      0.50 |      0.62 |
| simdutf C++ validate         |     17.78 |      2.45 |      2.45 |      2.45 |      2.45 |

vsx over scalar: ASCII 2.72x, Latin 4.45x, CJK 7.10x, box/mixed 2.75x,
emoji 2.82x. Wins over std validate on every class (1.48x-4.98x). Against
simdutf C++ validate: ASCII 1.45x and Latin 1.18x wins, CJK/box/emoji
0.90x-0.93x. simdutf8 has no POWER backend; its rows match std validate.

Short-input and error-position sweep (external /tmp/vsx-validate-sweep
probe, same pinning, median of 3 processes, ABBA order alternation):

- Below 64 bytes the threshold makes both levels the direct scalar call;
  measured 0.95x-1.00x, the ~1 ns residual being the std feature-detect
  load in `validate_with`'s `is_supported()` guard (ascii len=8: 18.0 ->
  19.0 ns).
- 64-96 byte inputs win big on non-ASCII (latin len=64: 8.8x, cjk 5.6x,
  emoji 4.2x); one-block ASCII is parity within the table-setup tax
  (len=65: 0.90x, len=96: 1.03x).
- Long valid inputs win 2.4x (ascii 1 KiB) to 14.3x (latin 64 KiB).
- Errors in the first block cost 2.0x-2.7x: byte 0: 22.6 -> 45.7 ns,
  byte 63: 26.3 -> 70.6 ns, byte 128: 36.0 -> 50.3 ns (0.71x).
- Errors at byte 1024 and 2047 are 1.6x-2.0x faster; truncated tails at
  the end of a 2 KiB input are 1.9x-2.0x faster.
