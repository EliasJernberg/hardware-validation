# J704 Linux #4892 CLPC and Power Saver runtime trial

The [contributor](https://github.com/aurora-silicon/linux/pull/4892) reports a J704 trial on 2026-12-06 with the CLPC device-tree properties from head `7b75ad7116b43c1f452abc88a345382515e5fbcb`. The properties were applied to the installed kernel's DTB with `dtc`. The report identifies kernel `7.3.0-1-56-ARCH`, DTB prefix `eeeadd95`, Aura `1.0.0b20-1`, and Aura Stage 2 prefix `8b4d8ce4`. The kernel booted with the default command line.

In a same-boot Balanced versus Power Saver comparison, the contributor measured settled SoC power of 23.68 W versus 7.35 W for CPU load, 22.68 W versus 8.53 W for GPU load, and 45.28 W versus 8.60 W for mixed load. In the mixed trial, the GPU cap stepped down before the CPU ceiling. Returning to Balanced or Performance cleared the limits. The contributor reported zero CLPC update errors across 45,469 samples, zero new kernel errors, and zero new failed units.

This trial covers the matching CLPC DT properties on the installed kernel. A full PR-kernel boot and deep sleep in Power Saver remain untested in this report.
