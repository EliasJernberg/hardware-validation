# ALARM Aurora #606 native eGPU package tests on J473

GX-ROWS tested `20ee09335baa12bfed8533e7d7d0add4423582c7` on J473
(T8112, native ARM64), with Linux
`7.3.0-669c36d9743b-47910677095.1-aurora-edge`. Both PKGBUILDs and
the `.install` script passed shell syntax validation. Python
compilation and `sources.json` parsing passed. The NVIDIA eGPU package
suite passed all five tests in 0.001 seconds.

The fixtures covered source pins, `dkms.conf` and the 16 KiB subpage
patches. The read-only run did not build or install Arch packages,
build DKMS modules or attach a physical NVIDIA eGPU.

[Exact-head native packaging receipt](https://github.com/aurora-silicon/alarm-aurora/pull/606#issuecomment-7511602809)
