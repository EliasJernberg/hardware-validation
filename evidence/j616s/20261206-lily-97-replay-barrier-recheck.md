# Lily #97 synchronized output replay on J616s M4 Pro

At Lily head `feeead3fe05d00d091d5593f27cc2cf84a4a5591`, the contributor reports 15 passing tests on M4 Pro (J616s / T6040, Borealis). The wide and small Q8_0 tests included mixed-range and uniformly-small rows, plus FP16 overflow fallback. The reported real-text 512p/32d run preserved all 32 tokens and digest `87b6459b39f336c8`. In three-pair prefill comparisons against `06ed2e2`, the reported 512p throughput rose from 643.4 to 669.6 tok/s and the 2048p throughput from 733.0 to 766.0 tok/s with matching respective digests. No kernel pin was reported.

The exact mixed-range test includes uniformly-small rows in the same tiles, so it also exercises the whole-tile FP32 fallback. Shader validation is separate from the native receipt.

[Exact replacement report](https://github.com/aurora-silicon/aurora-lily/pull/97#issuecomment-7450016998)

[PR test and benchmark details](https://github.com/aurora-silicon/aurora-lily/pull/97)
