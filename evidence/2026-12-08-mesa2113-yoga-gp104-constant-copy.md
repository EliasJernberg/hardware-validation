# Mesa #2113 NAK constant-copy reuse on GTX 1080

PASCAL-NVK tested `867dd121c13cf2a5d3eb32264e4f840d40409cdb` on a
Lenovo Yoga x86 host running Arch 7.3.6 with a USB4 GTX 1080 (GP104).
The tested Vulkan driver matches SHA-256
`e1f0974f5c48a18658697947e340beed178503f6f9741717ae5e0c9a15344d62`.
The driver ran from an overlay and the system Mesa installation was
preserved.

In one full-clock session, the exact PR build measured 4458.2, 4518.3
and 4441.0 GFLOP/s on the `compute.heavy` ALU workload. The upstream
baseline (`0242c59e`) measured 2937.8, 2929.2 and 2929.2 GFLOP/s. The
separate upstream-plus-patch build (`664d32e0`) measured 4612.8, 4483.9
and 4501.1 GFLOP/s. The Arch Mesa reference measured 3143.9, 3152.5 and
3152.5 GFLOP/s.

The three source variants had identical per-case outcomes across 5,335
selected Vulkan CTS cases. Each run had 5,310 passes, 25 unsupported
cases and zero failures, crashes or timeouts. The count includes the
five passing `opquantize` cases. The tested physical device was GP104.
The reported TU104 comparison used the offline shader corpus.

[Exact-head hardware report](https://github.com/aurora-silicon/mesa/pull/2113)

[Conformance recount and independent review](https://github.com/aurora-silicon/mesa/pull/2113#pullrequestreview-6239158524)
