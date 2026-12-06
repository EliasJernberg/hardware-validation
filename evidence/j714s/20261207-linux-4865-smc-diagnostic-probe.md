# J714s SMC diagnostic probe

The [J714s report](https://github.com/aurora-silicon/linux/pull/4865#issuecomment-7461744534)
identifies Linux #4865 head 75e23174e8c1d981e90050fcabcb6edfcad1f00a in kernel 7.3.0-j714s-b13+.

The hwmon and reboot drivers probed without warnings. The live
SMC reported one-byte hex_ metadata for FBAD and one-byte ui8 for
MESS. The clean boot produced neither diagnostic. This run covers
probe behavior on the live SMC and does not demonstrate reporting
of a nonzero fan fault mask or shutdown cause.
