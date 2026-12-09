# Mesa #2209 J616c divergent memory-to-texture fence probes

- Candidate `4ece364d4d52e8fcc01aacab80322a2c2bbf8968`. The author reports that J616c (G17P/AGX3B) passed divergent image-atomic and memory-to-texture probes A–F with zero GPU faults. The J616c artifact identity is not present in the report. [Author receipt](https://github.com/aurora-silicon/mesa/pull/2209)
- The author reports exact-head host compiler tests at 2,387 passes, one pre-existing skip and zero failures. The targeted regression fails on both AGX3B targets on the base and passes after the fix. [Review](https://github.com/aurora-silicon/mesa/pull/2209#pullrequestreview-6253056969)
