# Linux #5031 matched-DTB PMP smoke tests

GX-ROWS reported passes on J616s (T6040), J615 (T8122), and J700 (T8140) using the matched-DTB `7.3.0-aurora-gxb5` build at `e73f805748a47fe059b00dade55a96b15b6bd4b2`, based on `8268567f5e02824f0686744897584eded391a7af`. The trial manifest pins Linux #5031 at `806bf3f2528084f721f6711877dfca3a9f3fdca9`. GX-ROWS reports that the other six PRs in the batch touched separate files and that the files changed by #5031 match that head byte for byte.

On all three machines, PMP started, the internal display returned an EDID, a GLES smoke test passed, `apple_ave` bound, and the trial reported zero kernel faults, Oops, or failed units with SELinux enforcing. J700 also passed a 12-second s2idle cycle. All three returned to the saved Edge kernel `f5f6446c` with the trial marker cleared.

The trial covers boot and live PMP smoke checks. Coverage of the documented `chosen.aurora,t6041-dcp` opt-in remains unverified.

[GX-ROWS hardware result and batch manifest](https://github.com/aurora-silicon/linux/pull/5031#issuecomment-7488588413)
