# Aurora Lily #93 Qwen4 BF16 GEMM and Q8_0 decode on J716c

The author reports exact `ee2806f71a0ea9a8796e6fa60dffd2edf948e952` on the M5 Max running Linux `7.3.0-daily8+` and Mesa Borealis `26.3.0_devel.202610230917.2e0bdb2326f`. Seven selected kernel tests passed, plus one run with the shared-B opt-in. The default and opt-in produced 17/17 matching greedy tokens. An exact-head 4,096-token prefill and three-draft sanity run measured 5,393.9 prefill and 167.4 decode tokens/s, with 85.2% drafting acceptance and digest `dd72b1b755347f23`. The source report gives no Linux commit SHA. [Exact-head validation](https://github.com/aurora-silicon/aurora-lily/pull/93).

The author attributes the three-round performance table to earlier candidate `3d026eb` against base `64067e9`. The 5/5 Framework RADV tests are a separate corroborating platform. [Test scope](https://github.com/aurora-silicon/aurora-lily/pull/93).
