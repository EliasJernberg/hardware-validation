# Mesa #2122 reported J616c partitioned-subgroup verification

The contributor reports an ARM64 build and a live run on a J616c
M4 Max with zero GPU faults. The report does not name the tested Mesa
revision or the live workload. It separately reports 285 passing Asahi
host tests and success of the focused NIR partitioned-subgroup suite.

The source review found divergent-result classification failures in
clustered sums and NaN partitions, plus a SPIR-V signed result-type
restriction. Those controls and the limited hardware report cover
different behavior.

[Contributor test report](https://github.com/aurora-silicon/mesa/pull/2122)

[Exact-head source review](https://github.com/aurora-silicon/mesa/pull/2122#pullrequestreview-6239782978)
