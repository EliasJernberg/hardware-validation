# Mesa #2137 replacement-head Gallium timestamp retest

- PR https://github.com/aurora-silicon/mesa/pull/2137
- Exact head `2e2ddc2f10b814c2d3fcc14c737d948e011e4a85`.
- The contributor recorded the J773g native aarch64 retest in the PR's Tested field on 2026-12-09 AEDT. Tainted evidence: no.

The 32 native tests passed, including G18G compute resources and the advancing-clock fallback latch. Live GL timestamp cases B and C reported 9.32 ms and 9.40 ms, respectively, matching the GPU fence measurements. The contributor reported zero kernel log errors. These results cover the replacement head's query lifetime and fallback behavior.

## J473 Gallium overlay

GX-ROWS ran the Fedora 45 aarch64 overlay from run 48102072963 on J473 (G14G B0), with `git-2e2ddc2f10` verified under headless GBM. Sixteen in-flight flush and timestamp batches were strictly monotonic, the elapsed query reported 7,072,166 ns, and zero new GPU faults were observed.

[Exact-head J473 receipt](https://github.com/aurora-silicon/mesa/pull/2137#issuecomment-7523187178)
