# Installer #381 native Linux authorization regression checks

GX-ROWS built and ran the project's Linux POSIX authorization tests at exact `397eda8ccdca054296e9af3f2b0785f45cbb7493` on J700 (T8140, boot `e229cdb6`) and J413 (T8112, boot `a3edc064`) with GCC 16.2.1. Both hosts built the same test binary and passed all checks without rebooting. The macOS RecoveryOS execution row remains separate. [Native test report](https://github.com/aurora-silicon/aurora-installer/pull/381#issuecomment-7535171527)
