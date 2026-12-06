# J613 firmware 27.2 XRGB panel regression check

The contributor reports J613 (T8122, M3 MacBook Air) running
[Linux #4663](https://github.com/aurora-silicon/linux/pull/4663#issuecomment-7457078900)
at `7ff22ce7b0bbf4a3da63b3238c8d0cecc689e2da` with firmware 27.2
and the default kernel command line.

The internal panel remained active at 2560×1664 and 60 Hz after cold
boot, one s2idle cycle and one suspend-to-RAM cycle. The six reported
plane-format lists matched baseline at all three points. The
contributor observed no opaque-X property calls, DCP warnings or
errors, and zero failed systemd units.

This device uses the unchanged panel path. This row covers
non-regression only. In-scope T6050, T8142 and T6041 panels, external
display behavior, DPMS and pixel CRC were outside this trial.
