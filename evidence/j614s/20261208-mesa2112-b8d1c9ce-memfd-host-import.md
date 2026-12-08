# Mesa #2112 Vulkan host imports on J614s

The contributor tested Mesa `b8d1c9cec7bd9f8525b6578a3b89d8574570869e` on a
J614s MacBook Pro. The focused host-alias tests passed, including live
`memfd` mapping queries and comparison with the `/proc/self/maps` path.
The full Asahi suite reported 338 passes, three skips and zero failures.

In a live Vulkan host-import workload, disjoint memfd imports avoided the
alias transition. The contributor reported 1,431 of 1,600 imports as
unaliased and a drop in the recorded `live_max` counter from 1,384 to 194.
Cross-address aliases and self-aliases continued to trigger the strong CDM
flush path. The workload reported zero GPU faults or recoveries.

[Contributor native workload and test details](https://github.com/aurora-silicon/mesa/pull/2112)
