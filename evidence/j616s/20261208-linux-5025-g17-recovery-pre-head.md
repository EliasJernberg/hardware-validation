# Linux #5025 pre-change G17P recovery observations on J616s

The contributor reports observations from the M4 Pro MacBook Pro (J616s) on the m4.255 test kernel with firmware 25G83. Across fourteen GPU recovery events, the old attribution logic cleared the firmware's blame for the affected render. The author used the observations to correlate the recovery record with the render's sequence.

The native observations predate b46428f4f3e60aed9e5ffbcc16a9797083357819. The author reports 755 passing in-tree KUnit tests, one skip and 83 passing host harness cases at the review head. The new attribution behavior on J616s remains unverified.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5025)
