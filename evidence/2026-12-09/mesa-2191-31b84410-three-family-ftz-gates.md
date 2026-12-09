# Mesa #2191 FP16 flush-to-zero feature admission on three GPU families

The operator tested Mesa `31b84410309eabe4113774241890f10ddea2e69c` via Borealis overlay run `48217450745`. The mapped `libvulkan_asahi.so` had SHA-256 `ea1146aa913f8ac80d90d63885e889ff64dc0984e624ab633a5beffe42d2283e`. Both normal and spill modes passed on each host. No new GPU faults were reported. Tainted evidence: no. [Exact-head overlay test](https://github.com/aurora-silicon/mesa/pull/2191#issuecomment-7539176170)

| Host | GPU | `shaderDenormFlushToZeroFloat16` |
| --- | --- | --- |
| J700 | G17P B1 | 1 |
| J473 | G14G B0 | 0 |
| J316s | G13S C0 | 0 |

This is feature admission coverage. The separate J773g result exercises the FP16 arithmetic. [J773g CTS](mesa-2191-31b84410-j773g-fp16.md)
