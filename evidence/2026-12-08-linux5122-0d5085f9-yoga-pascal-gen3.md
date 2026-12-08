# Linux #5122 Pascal eGPU link speed on Lenovo Yoga

The author tested a GTX 1080 GP104 in a USB4 enclosure on an x86-64 Lenovo Yoga
running Linux `7.3.6-arch1-2` with NVK Mesa `26.3.1-arch1.3`. The tested
out-of-tree nouveau module was built from change `0d5085f9380c7d9941c71a69031657eebc5e4a93`.

PCIe link speed changed from 2.5 to 8.0 GT/s at the same x4 width. In the
64 MiB Vulkan transfer test, host-to-device throughput rose from 0.598 to
2.759 GB/s and device-to-host throughput rose from 0.508 to 3.274 GB/s. The
author reported zero GPU faults or warnings and four passing focused Host
cases. This is an x86-64 USB4 eGPU result; an Apple-hosted eGPU was outside
the test.

[Author measurements and exact revision](https://github.com/aurora-silicon/linux/pull/5122)
