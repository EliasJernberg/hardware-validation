# J615 matched-DTB panel check on Linux #2360

The [GX-ROWS hardware report](https://github.com/aurora-silicon/linux/pull/2360#issuecomment-7467561569)
covers J615 with Linux `e4964f44bfb0ee8082e84fb6b21864aed6db1f98` and
the matching `apple/t8122-j615.dtb` from the
[exact cloud artifact](https://github.com/aurora-silicon/cloud-build/actions/runs/47701271527).
The tested DTB has SHA-256 prefix `523923701689b047`. A guarded one-shot
booted the exact kernel and consumed the trial Stage 2. The candidate
retained Aura 1.0.0b19, U-Boot and the saved boot configuration.

Both DCPs bound and the internal eDP panel started. Requested and actual
brightness matched at 50, 250, 500 and 300, with eight DCP brightness
events. One 12-second s2idle cycle using the PMU RTC passed; the eDP panel
remained enabled at brightness 300. There were zero failed units and
SELinux was enforcing. The HID report and the single power-profiles AVC
also appeared on the saved kernel.

The panel compatible `apple,panel-j615` was independently verified in the
exact artifact at `/soc/dcp@28ec00000/panel`. The operator restored the
saved `f5f6446c0265` kernel and Stage 2 `d06018b5`, cleared the one-shot
state and removed the test kernel.
