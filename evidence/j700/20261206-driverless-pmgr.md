# J700 idle PMGR domains with the Linux #4535 DTB

The MacBook Neo (J700, T8140) booted the guarded trial with
`t8140-j700.dtb` (`2750cd33331de471`) from Linux
`041e34268a1abd85e20c6903d9eeaa115e416a54`. The kernel was saved EDGE
`7.3.0-1675a62307d2-47318133913.1-aurora-edge` with the default command line.
The PMGR readback showed `fpwm0`–`fpwm2`, `pms_fpwm0`–`pms_fpwm4`,
`ane_sys` and `pmp-gfx` at `off-0`. The machine returned to its saved
Stage 2 with SELinux enforcing and zero failed units.

Source [Linux #4535 J700 row](https://github.com/aurora-silicon/linux/pull/4535#issuecomment-7440258999).
