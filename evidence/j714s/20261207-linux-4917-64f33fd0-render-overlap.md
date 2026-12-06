# J714s Linux #4917 render overlap benchmark

The [maintainer's J714s report](https://github.com/aurora-silicon/linux/pull/4917) identifies Linux head `64f33fd013aaf9bf7bdd1470675ee9a91e1d7927` on the M5 Pro (T6050, G17S) with the `m5-rc79` Mesa ICD.

The GTA V B1 benchmark at 2560 by 1440 averaged 81.581 FPS against the reported 75.805 FPS baseline, a 7.62% increase. The report gives 91.0% GPU utilization, 16 SLC planes, zero faults and zero clamps. This is a performance result for the reported workload. The baseline kernel revision and attachment readback results are unreported.
