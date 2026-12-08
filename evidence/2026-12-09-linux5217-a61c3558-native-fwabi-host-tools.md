# Linux #5217 native aarch64 firmware-ABI host tools

GX-ROWS ran the exact `a61c3558544457e46051fab6a876f6cefc0cd87a` source subset (archive SHA-256 prefix `96086b00f2b712fc`) with Python 3.15.2 on J473 (T8112, boot `5fc280f5`) and J316s (T6000, boot `3ac2f276`). All nine firmware-ABI host-tool suites passed on both machines, including the DCP method-size and renumbered-tag checks. The run required no reboots. It covers native execution of the host tools. [Exact native receipt](https://github.com/aurora-silicon/linux/pull/5217#issuecomment-7533650297)
