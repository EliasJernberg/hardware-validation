# J775c Mesa synchronization resolver

The Mesa #1714 author reports loading the exact ICD from source
`ab17140e314bcc50f3fde64a9deb3d9ec0455a69` on the M5 Max Mac Studio (G17C B1)
with kernel `7.3.0-1-84.20261205-ARCH`. The runnable Asahi suite passed 264
cases. The patched ICD passed 634 Vulkan CTS cases with one unsupported
selection and zero GPU or kernel faults. The reported CPU profiles and
paired workload measurements compare against `f59282c04a1c` on this machine.

[Author's J775c test and performance report](https://github.com/aurora-silicon/mesa/pull/1714)
