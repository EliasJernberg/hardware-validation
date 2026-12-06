# Mesa #1789 bounded-loop replacement on J614s

The contributor reported a J614s M4 Pro run of exact `521bd8c0d50bc2e93ddab43d582b7f41aaf9b56f`. The Asahi suite passed 263/263, including 10/10 bounded-loop cases. SmolLM3-3B Q4_K measured 1,037.43 ± 1.56 tokens/s at pp512 and 90.70 ± 0.09 tokens/s at tg128. Greedy decode was bit-exact and zero GPU faults were reported.

[Contributor replacement result](https://github.com/aurora-silicon/mesa/pull/1789#issuecomment-7450183118)
