# J616c Linux #4932 dark-wake validation

The [PR author's J616c report](https://github.com/aurora-silicon/linux/pull/4932) gives kernel head `4be44ee5dbf654fec54337592820e53175de2089` and kernel release `7.3.0-j616c-nixos` on a 40-core M4 Max (T6041) with macOS 27.2 firmware. Closed-lid USB-C and MagSafe events decoded the PMGR and SMC wake reasons, kept the display off during dark wakes, and suppressed the spurious post-resume EDAC source 9 event. A subsequent full wake and repeat suspend/resume passed. This row records the author's normal-event hardware observations on J616c.
