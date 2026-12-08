# Mesa #2169 native buffer-copy recheck at 9e061a96

GX-ROWS tested exact `9e061a962a5ffd93875fc8694dac389b63a2a5e8` using Fedora 45 overlay run `48173321607` (SHA-256 prefix `a13553394d8a`) on J700 (G17P B1, five active GPU cores) and J616s (G16S B1). Both ran the Borealis overlay on Linux `7.3.0-669c36d9743b-47910677095.1-aurora-edge` in normal and forced-spill modes. The overlay was present in each process map.

All four arms returned bit-exact data for the four buffer sizes, including the unaligned 131,073-byte case. No new GPU faults were observed. These are copy correctness results for the replacement overlay. The earlier performance A/B is recorded separately. [Exact native receipt](https://github.com/aurora-silicon/mesa/pull/2169#issuecomment-7533347718) [Earlier A/B](2026-12-09-mesa2169-d22bfbc9-pbe-copy.md)
