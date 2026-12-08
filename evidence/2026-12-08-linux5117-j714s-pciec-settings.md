# Linux #5117 PCIe-C settings on J714s

The author reported equivalent PCIe-C settings tested on J714s (M5 Pro) with a Barlow Ridge Thunderbolt 5 dock and an RTX 5070. The tuned link ran at Gen4 x4 under sustained 4K at 240 Hz and uncapped GTA V Enhanced benchmarks. The report records zero AER, uncorrectable-status and correctable-status errors. The settings covered ASPM L0s/L1 disabled, 128-byte MRRS, and Range C completion timeout.

Linux #5117 at `5c257f80cbe5a96df3141912afd9daa4e88e122e` moves those settings into the kernel. This evidence covers the settings and configuration in the author’s report. A boot and runtime test of the integrated kernel from the submitted head remains due.

[Native settings report](https://github.com/aurora-silicon/linux/pull/5117)
