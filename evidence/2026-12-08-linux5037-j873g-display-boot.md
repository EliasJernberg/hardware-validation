
## J700 and J615 regression checks

GX-ROWS tested the same PR source in file-disjoint batch6 kernel `c8ceb7ca78b2` (`7.3.0-aurora-gxb6`). The batch manifest reports that the files changed by #5037 were byte-identical to the reviewed head. Both J700 (T8140) and J615 (T8122) bound both expected display coprocessors and drove their internal displays. Both completed the GLES smoke test with zero new kernel faults, no oopses, and no failed services, then restored their production kernels. J615 also completed the RTC1 s2idle check. These runs cover regression on the existing display paths. The J873g report above covers the target dual-display reboot.

[GX-ROWS batch6 result](https://github.com/aurora-silicon/linux/pull/5037#issuecomment-7488967053)
