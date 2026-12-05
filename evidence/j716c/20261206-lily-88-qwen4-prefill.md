# Aurora Lily #88 Qwen4 on J716c

The author reports 14/14 selected Vulkan tests on J716c (M5 Max, 40-core G17X) at Lily `64067e9396d64d13a6282a3f3160aecf1521acd8`, using Linux `7.3.0-daily7+` and Mesa Borealis. The report does not provide a kernel source SHA or Mesa build ID. [Author test and benchmark report](https://github.com/aurora-silicon/aurora-lily/pull/88).

For the 40-layer `UD-Q8_K_XL` model, the PR reports three interleaved A/B rounds against `4712257`. Median prefill rose from 4,847.0 to 5,756.2 tokens/s at 4,096 tokens and from 4,501.0 to 5,559.0 tokens/s at 8,192 tokens. Eight-thousand-token drafted decode rose from 170.0 to 171.6 tokens/s with 92.2% acceptance. The report does not identify the candidate commit for those medians separately. It attributes the separate peak of 173.1 tokens/s to pre-rebase `f7ec768`. [Benchmark results](https://github.com/aurora-silicon/aurora-lily/pull/88).

The author's probe against `4712257` matched 17/17 argmax choices on the short coding prompt and 14/17 on a 3,072-token sparse prompt. The latter run reported maximum absolute logit delta 0.736. [Numerical comparison](https://github.com/aurora-silicon/aurora-lily/pull/88).
