# J775D DPTX probe and boot

[Hardware report](https://github.com/aurora-silicon/linux/pull/4834#issuecomment-7462086555)

The report identifies Linux #4834 head 47bd4b0e24514599a33847d799071ef89e235a9b
on main c736c4601b19 with #3989. J775D booted in 66 seconds, the
T6050 DPTX PHY bound, and the DCP initialized both remote ports.
Vulkan smoke passed 8/8 with no new kernel errors. No external
monitor was attached, so live link training, hotplug and
reconfiguration were outside the run.
