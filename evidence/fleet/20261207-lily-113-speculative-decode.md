# M1, M4 and M5 speculative decode benchmarks

The [Lily #113 author](https://github.com/aurora-silicon/aurora-lily/pull/113)
reports 23 passing GPU unit tests on M5 Max and 10 passing GPU
GEMV/prefill tests on M1 and M4 Air, with 128/128 bit-exact greedy
tokens in the latter parity check. Reported M5 Max interleaved
benchmarks compared the trial against 252d36d. The M1/M4 numbers
compare 252d36d against main. For example, on M1, Qwen3.5-4B
1K prefill increased from 95.8 to 127.9 tokens per second.
The PR head at readback was 351000a13dd8009a2d14ff8966e9bf2df9c879a4.
The report gives different revision scopes for the comparisons and
does not establish exact-head coverage across all three machines.
