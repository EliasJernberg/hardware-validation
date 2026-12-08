# Linux #5096 J473 PCIe deep-sleep prototype

The author reports three committed deep-sleep cycles and one s2idle cycle on J473 (Mac mini M2) with firmware 27.2 and the r23c-pcie-fix prototype. The resume counter advanced from 0 to 3 across the three deep sleeps. Wi-Fi/Bluetooth, xHCI, gigabit Ethernet, HDMI and NVMe recovered on resume. The reported elapsed time was 0.985 seconds, with no DCP crash lines and a matching 16 MiB direct-I/O read. [Prototype result](https://github.com/aurora-silicon/linux/pull/5096)

The exact-head J473 repeat for `cf9f94157866596ed6bae4ab55fa5b1b0e6ee54a` is tracked separately. [Exact-head build](https://github.com/aurora-silicon/cloud-build/actions/runs/47955831316)
