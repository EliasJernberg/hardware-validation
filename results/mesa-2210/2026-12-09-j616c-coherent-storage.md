# Mesa #2210 J616c coherent storage tests

- Candidate `0004ded511a00f890214d7222227e402b840c83c`. The author reports that multi-cluster producer/consumer and coherent storage-image probes on J616c (G17P/AGX3B) passed with zero GPU faults. The native artifact identity is unavailable in the report. The author also reports 287 exact-head host tests passed. [Author receipt](https://github.com/aurora-silicon/mesa/pull/2210)
- The exact candidate still has a review finding on the AGX3B memory-to-texture rendezvous in divergent shader control flow. [Review](https://github.com/aurora-silicon/mesa/pull/2210#pullrequestreview-6253143841)
