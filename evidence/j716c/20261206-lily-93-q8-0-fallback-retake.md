# Lily #93 Q8_0 retake on J716c

Erik Bourget reports an Apple M5 Max J716c (`ewb-m5`) run of exact Lily
`dbfba0cf06788c6d66c4d5d993fc279aa243fea4` using Linux
`7.3.0-daily8+` and Mesa Borealis. Seven of seven default G17X unit tests
passed in 3.10 s. The opt-in shared-B GEMM test passed in 2.12 s.
The author separately reports seven of seven tests on RADV.
The exact J716c run covers the default and opt-in paths available on that GPU.
Independent host compilation checked both shaderInt8 feature outcomes.
The older interleaved performance measurements predate this revision.

[Exact-head native results and source changes](https://github.com/aurora-silicon/aurora-lily/pull/93#issuecomment-7446877920).
