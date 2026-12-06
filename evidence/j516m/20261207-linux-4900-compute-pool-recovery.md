# J516M Linux #4900 compute-pool recovery on the Omarchy kernel

The [contributor](https://github.com/aurora-silicon/linux/pull/4900) reports a J516M M3 Max (T6034, G15C) trial of the Linux #4900 change from head `732c5cd8bed31b266676bac7e2b3aaaf1a480756`. The tested kernel was Omarchy `carry/aurora-7.3` at `3058cc5` with local G15 recovery patches and this change. The report identifies Omarchy Mesa `e705eca833f` with T6034 admission and Aura `1.0.0b13`.

The compute pool recovered to 22,528 pages after each of three compute kills, and all recovery probes passed. The post-recovery Vulkan CTS sample matched the clean-boot run case by case, with 13,177 passes, 19,298 unsupported cases, zero failures, and zero GPU timeouts. The contributor reported zero new kernel errors and no failed units.

The result covers the Omarchy candidate. A boot of the exact PR kernel on a main-supported T6030 or T6031 remains pending.
