# Mesa #1789 bounded-loop versioning on J614s

The contributor reported testing exact Mesa `148acbbd06f4ef0a1a992ab547a10094b7838c87` on J614s (M4 Pro, G16S B1), with kernel 7.3.0-9-1-ARCH. The Asahi suite had 263 passes, no failures, and two skips. The focused bounded-loop and aligned-loop suites passed 6/6 and 13/13. An ABBA run of SmolLM3-3B Q4_K_M raised `pp512` from 1016.76 to 1035.70 tokens/s (+1.9%). The 64-token greedy output matched the baseline and the contributor reported zero GPU faults. This result covers the named model and GPU.

[Contributor report](https://github.com/aurora-silicon/mesa/pull/1789)
