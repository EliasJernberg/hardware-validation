# Linux #4656 binned M5 Ultra core counts on J775D

On J775D with 64 enabled of 80 slots, the contributor tested exact `00afcd8a0a961408fb4e36e9bf9a11ec48b6960e` against its bare main base on the 27.0 stub (`26A428`), with both arms pinned to Die 1. InitData acknowledged on both dies, Vulkan compute/chain/timestamp passed 200/200, 300/300 and 20/20, and heavy rendering reached 878.81 vs 878.11 Gpix/s with zero new kernel errors.

Separate 27.2 evidence used a combined build with Linux #2866. It passed Vulkan API smoke 8/8 and sustained heavy rendering for 60 seconds with zero new GPU errors. That combined run supplements the exact 27.0 result.

[Contributor A/B and combined results](https://github.com/aurora-silicon/linux/pull/4656)
