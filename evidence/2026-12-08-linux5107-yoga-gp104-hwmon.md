# Linux #5107 live GTX 1080 hwmon verification

NEON-PASCAL-PM tested exact `e8983019a480416d1f05ee87603d606da1764760`
on an x86 Lenovo Yoga running Arch `7.3.6-arch1-2`, with a GTX 1080
(GP104) in a USB4 enclosure. The tester verified module source version
`62168533A0A08D6791DEE89`.

The driver reported the locked power sensor once. `power1_max` and
`power1_crit` exposed the board's configured 250 W and 300 W limits.
A measured `power1_input` was absent, and the driver exposed neither of
the former estimated-power attributes. These are the live device
results for the locked-sensor case. The session restored the preceding
Nouveau module and verified the display manager was active.

[Exact-head physical GTX 1080 receipt](https://github.com/aurora-silicon/linux/pull/5107#issuecomment-7515874644)

[Separate Mac kernel regression receipt](https://github.com/aurora-silicon/linux/pull/5107#issuecomment-7515654953)
