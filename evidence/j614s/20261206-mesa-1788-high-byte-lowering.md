# Mesa #1788 high-byte lowering on J614s

The contributor reported native tests on J614s (M4 Pro, G16S B1) with exact Mesa `778671fd969caae25c8a219dd8c5ca4b41e539d2`. The Asahi suite had 263 passes and two skips. An interleaved A/B run of SmolLM3-3B Q4_K_M reported `tg128` increasing from 78.07 to 85.90 tokens/s and `pp512` changing from 1016.6 to 1018.5 tokens/s. Q4_K and Q6_K inner-loop instruction counts fell, with zero spills. The 64-token greedy output matched the baseline, and the contributor reported zero GPU faults. This result covers the named model, preset and machine.

[Contributor report](https://github.com/aurora-silicon/mesa/pull/1788)
