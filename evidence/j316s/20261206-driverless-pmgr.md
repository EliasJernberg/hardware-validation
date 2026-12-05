# J316s idle PMGR domains with the Linux #4535 DTB

The MacBook Pro (J316s, T6000) booted the guarded combined kernel
`7.3.0-k4543b+` with the default command line and `t6000-j316s.dtb`
(`ad2ce8fa7a572494`) from Linux
`041e34268a1abd85e20c6903d9eeaa115e416a54`.
The peripheral timer PWM node was disabled. PMGR readback showed
`fpwm0`–`fpwm2`, `ane_sys`, `ane_sys_cpu` and `ane_set0`–`ane_set4`
at `off-0` with the ANE suspended. A ten-second PMU RTC freeze cycle passed.
The machine restored saved EDGE with SELinux enforcing and zero failed units.

Source [Linux #4535 J316s row](https://github.com/aurora-silicon/linux/pull/4535#issuecomment-7440307115).
