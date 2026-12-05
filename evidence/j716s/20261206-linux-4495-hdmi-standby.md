# J716s fixed HDMI standby on Linux #4495

The board operator reported PASS on a J716s MacBook Pro 16-inch (T6050) running Omarchy and Aura stage 2 `next10-hdmi-silent-nh`. The booted kernel identified itself as `7.3.0-ge54644a0f6ef`. The operator reports that this is aurora main `2cfb530a3050` plus the J716s daily with all PR production changes across five files applied. The reviewed PR head is `24c71cb082c7e313ba3d382d9defb4362d95b920`. Its delta from `e5d091ebc88133231626354e0db940951be494df` changes only the host selftest fixture.

The boot completed in 55 seconds without failed units, WARN, Oops, or SError. Fixed HDMI drove 2560 × 1600 at 165 Hz with DSC off. The monitor entered DPMS off and stayed dark without an unplug notification, no-signal display, or relight. It returned to 2560 × 1600 on wake. The operator also verified the internal panel, an external USB-C display, Wi-Fi, speakers, Touch ID, and the trackpad.

This is a native receipt for the production patch on the operator's daily kernel. Build identity remains `e54644a0f6ef`.

[Operator's hardware report](https://github.com/aurora-silicon/linux/pull/4495#issuecomment-7438454698)
