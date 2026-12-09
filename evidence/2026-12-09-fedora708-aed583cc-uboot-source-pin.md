# Fedora #708 U-Boot source pin on J413 and J616s

The signed combo34 one-shot on J413 (M2 Air) and J616s (M4 Pro) reported U-Boot `89daa88a0401`, the source revision pinned by Fedora #708 at `aed583cc60a83d353dd6e8ea62352cd45454404c`. The combined kernel was Linux `ea4acfa9aad1` with Aura `452c1d8a4777`. J413 reached SSH in 41 seconds and J616s in 40 seconds. Both passed three GL checks, woke from RTC s2idle in 21 seconds, and returned to their saved boots.

This records native boot evidence for the pinned U-Boot source in the combo34 image. Native installation and boot of the Release 19 Fedora RPM remain pending. [Fedora source-pin report](https://github.com/aurora-silicon/fedora-aurora/pull/708)
