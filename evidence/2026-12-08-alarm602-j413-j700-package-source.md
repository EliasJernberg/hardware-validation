# ALARM #602 package-source checks on J413 and J700

GX-ROWS tested exact head `d03bf5d95a8bc774c53f25a6c467de343b5320f5` on native aarch64 J413 (T8112) and J700 (T8140), both running `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. Both passed PKGBUILD shell syntax, Python compilation and all four `test_prores_v4l2.py` cases. SELinux was enforcing and both machines reported zero failed units.

These were read-only package-source checks with no reboot. The published runtime encoder results for the common patch were obtained separately under Fedora.

[Exact-head GX-ROWS result](https://github.com/aurora-silicon/alarm-aurora/pull/602#issuecomment-7487767372)
