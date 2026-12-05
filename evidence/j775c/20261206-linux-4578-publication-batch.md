# J775c G17C B1 lazy publication batch candidate

The [Linux #4578 test report](https://github.com/aurora-silicon/linux/pull/4578) records a four-boot A1/B1/B2/A2 comparison on the same M5 Max. Baseline `e15466c02f70` and candidate `e534cb4f9bd44c28df830d49dc049a5c6ace6ecc` used the same kernel configuration and Borealis userspace. The author reports the default kernel command line.

| Exact candidate B1 test | Result |
| --- | --- |
| Vulkan API smoke | 8/8 passed |
| Vulkan synchronization smoke | 12/12 passed |
| Vulkan stress suite | 17/17 passed, 0 failed and 0 skipped in 83 s |
| Kernel log and systemd | 0 GPU faults or errors and 0 failed units |

The two candidate boots averaged 27.57 µs versus 27.86 at render depth 8 and 26.89 µs versus 27.19 at depth 32. Each candidate boot was faster than each baseline boot for those workloads. Compute depth 32 measured 16.50 µs versus 16.44 µs. This is an author-reported performance and conformance result. The report leaves M4 G17P/G17S and forced publication failure or spare-pool exhaustion untested.
