# Mesa #1818 shared-memory-bounded load scheduling on J614s

The contributor reported a J614s M4 Pro A/B/B/A run at exact `599cf0e4a3e95d04a803cef5bf45fa6e6c1b6e46`. SmolLM3-3B Q4_K prompt processing rose from 1,038.82 to 1,072.16 tokens/s at pp512; tg128 was 90.50 versus 90.61 tokens/s. Greedy decode was bit-exact with zero reported GPU faults. Q4_K and Q6_K matvec both emitted fewer instructions with zero spills and fills. All 263 Asahi suite cases passed.

The run covers the cooperative-matrix workload. It does not compare ordinary flat-load scheduling outside that path.

[Contributor exact result](https://github.com/aurora-silicon/mesa/pull/1818)

## Replacement head

The contributor reported a second J614s M4 Pro A/B/B/A run at exact `5b8764c2285fef42e9fca0b1a7f906b91392a8c6`. All 263 Asahi suite cases passed, including `ShmemBoundedCoopLoopWidensLoadHoisting`. SmolLM3-3B Q4_K pp512 rose from 1,038.82 to 1,071.39–1,072.16 tokens/s, and tg128 rose from 90.50 to 90.76 tokens/s. Greedy decode was bit-exact with zero reported GPU faults. The Q4_K and Q6_K kernels used fewer instructions, with zero spills, fills and scratch. This row covers the cooperative workload.

[Contributor replacement-head result](https://github.com/aurora-silicon/mesa/pull/1818#issuecomment-7450794396)
