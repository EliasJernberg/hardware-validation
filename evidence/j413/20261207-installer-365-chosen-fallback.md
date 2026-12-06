# J413 installer chosen-property fallback

The [J413 report](https://github.com/aurora-silicon/aurora-installer/pull/365#issuecomment-7460664611)
identifies installer #365 head f6a20838f8f37cb2db24fdbc9f79ed5a979cce41
on Linux 7.3.0. Native arm64 pytest passed 519 tests with 17 skips.
Read-only live fallback selected the legacy properties and resolved
the mounted ESP for the Wi-Fi firmware and whole-disk readers. The
readers also returned firmware version 27.2, and systemd accepted the
unit's alternative property conditions on the running system.
