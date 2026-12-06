# Lily #97 mixed-range prefill recheck on J616s M4 Pro

At Lily head `720c45fec1e067dfb70227589bc4797a967a912b`, the contributor reported passing within-row Q8_0 cases for activations `2^-32` and `1.5 * 2^-24` on wide and small dispatches. The reported real-text 512p/32d greedy digest was `87b6459b39f336c8`, and the three-pair interleaved comparisons were +2.3% at 512p and +3.0% at 2048p. The report gives no kernel pin.

[Exact-head hardware and regression report](https://github.com/aurora-silicon/aurora-lily/pull/97#issuecomment-7449683897)
