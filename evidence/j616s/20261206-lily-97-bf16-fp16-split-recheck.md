# Lily #97 native BF16 and FP16 fallback recheck on J616s

At Lily head `1dcc2fa50a79c03a496d804f7d26ea920238e59e` the contributor reports passing tests on M4 Pro (J616s / T6040) for the native BF16 and explicitly selected FP16 wide and small paths. The isolated test probes BF16 values from 2^-32 through 1.25 × 2^-16 with no uniformly-small row in the tile. The contributor identified a Borealis/NIR optimization on the earlier head that was masked by whole-tile replay and verified the integer predicate replacement here.

Three-pair comparisons against `06ed2e2` moved from 643.3 to 656.5 tok/s at 512p and 732.4 to 750.4 tok/s at 2048p, with identical digests. Real-text 512p/32d moved from 615.3 to 623.4 tok/s with digest `87b6459b39f336c8`. No kernel revision was reported.

[Exact replacement report](https://github.com/aurora-silicon/aurora-lily/pull/97#issuecomment-7450612128)

[PR test and benchmark details](https://github.com/aurora-silicon/aurora-lily/pull/97)
