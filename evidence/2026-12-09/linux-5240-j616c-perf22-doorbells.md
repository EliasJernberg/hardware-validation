# Linux #5240 pre-rebase G17 inline doorbell trial

The author reports a clean boot, sustained multi-command Vulkan workloads and zero GPU faults on J616c (M4 Max, G17P) with the earlier `perf22` build. The report does not identify an exact kernel commit for that build. The current PR head is `f4ff0ca8891ab65083da43d324474d4cb2780df2`, and its native compile and boot row is pending. Tainted evidence: no. [Author's test report](https://github.com/aurora-silicon/linux/pull/5240)
