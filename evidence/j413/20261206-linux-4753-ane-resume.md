# J413 ANE probe, guards and suspend regression

The contributor reports J413 (T8112 M2, system firmware 27.2.1)
running [Linux #4753](https://github.com/aurora-silicon/linux/pull/4753#issuecomment-7457352004)
at `4f5d25c533214b7dda894113189dd641f7668b2c` in a guarded one-shot
boot with the default kernel command line. The later PR head
`c4d774f85bc343a9d9ac91f3f5d746539a5b8a17` changes only the KUnit
fixture, as independently verified from the source diff.

Boot and ANE probe passed. GET_CAPS reported ABI 3 and H14.
Nonzero flags and unloaded mmap were rejected with EINVAL. The report
records 20 successful open/GET_CAPS/close cycles, two successful
suspend-to-RAM cycles with post-resume guard checks, and zero ANE or
kernel warnings. Live unbind was unavailable on this platform.
This result covers the previous PR head. The current head's native
16 KiB J516s fixture rerun remains open.
