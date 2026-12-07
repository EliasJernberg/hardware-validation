# ALARM #593 packaged ESP selection on J413

GX-ROWS tested the exact packages built at 3c346f3376e37db9b3145fc48bb0bc2cf462e910 from [CI run 47708221533](https://github.com/aurora-silicon/alarm-aurora/actions/runs/47708221533). The MacBook Air M2 (J413, T8112) ran Fedora 45 EDGE kernel 7.3.0-f5f6446c0265-47515862135.1-aurora-edge with SELinux enforcing and zero failed units.

The packaged helper resolved the live device-tree ESP to the mounted ESP. The preferred, fallback and malformed-input cases passed, as did 54/54 packaged-file tests. The packages were unpacked for the run. A boot with Arch mkinitcpio remains untested in this receipt.

[Native hardware result](https://github.com/aurora-silicon/alarm-aurora/pull/593#issuecomment-7468609123)
