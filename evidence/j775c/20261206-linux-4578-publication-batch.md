# J775c G17C B1 lazy publication batch candidate

The [Linux #4578 test report](https://github.com/aurora-silicon/linux/pull/4578) records a four-boot A1/B1/B2/A2 comparison on the same M5 Max. Baseline `e15466c02f70` and candidate `e534cb4f9bd44c28df830d49dc049a5c6ace6ecc` used the same kernel configuration and Borealis userspace. The author reports the default kernel command line.

| Exact candidate B1 test | Result |
| --- | --- |
| Vulkan API smoke | 8/8 passed |
| Vulkan synchronization smoke | 12/12 passed |
| Vulkan stress suite | 17/17 passed, 0 failed and 0 skipped in 83 s |
| Kernel log and systemd | 0 GPU faults or errors and 0 failed units |

The two candidate boots averaged 27.57 µs versus 27.86 at render depth 8 and 26.89 µs versus 27.19 at depth 32. Each candidate boot was faster than each baseline boot for those workloads. Compute depth 32 measured 16.50 µs versus 16.44 µs. This is an author-reported performance and conformance result. The report leaves M4 G17P/G17S and forced publication failure or spare-pool exhaustion untested.

## Replacement head 1cf9a466

The author reports a second J775c G17C B1 trial with exact Linux `1cf9a4666093519e10588fc67ba424a22faa9142`, the default kernel command line and Borealis Mesa 26.3.0-devel. The Vulkan API smoke passed 8/8, synchronization smoke 12/12, timeline wait 7/7, targeted stress 3/3, and the full stress suite 17/17 in 83 s. The kernel log had zero GPU faults, errors or warnings, and there were zero failed units. The four-boot performance measurements above still refer to `e534cb4f`. The 708 passing arm64 KUnit cases include a single-handle overflow case. The source report does not give a bare-metal measurement for concurrent overflow ownership. [Linux #4578](https://github.com/aurora-silicon/linux/pull/4578).
