# Fedora Aurora #573 paired GStreamer packages on J616s

- Revision: `352ad321f955d3042ffd5cea1e9d35a26441cbcb`.
- Target: J616s T6040, Fedora 45 AArch64, tested with an isolated extraction of the exact native RPM pair from run `47460510458`.
- Result: Both RPM capabilities match and the extracted V4L2 plugin loads the matching libgstvideo. P210 is advertised. Software conversion passed 30/30 buffers, and an I422_10LE/P210 round trip had zero sample diffs. Four native AVD inputs covering NV12, NV16 and P010 passed 12/12 frames each. The hardware P010 to software P210 pipeline passed 12/12 buffers.
- Scope: the saved kernel correctly refused native 10-bit 4:2:2 capture without the companion Linux change. The isolated run required no reboot or system RPM change and reported no new media faults or SELinux denials.
- Source: https://github.com/aurora-silicon/fedora-aurora/pull/573#issuecomment-7465222248
