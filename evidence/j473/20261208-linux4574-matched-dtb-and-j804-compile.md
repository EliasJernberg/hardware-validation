# Linux #4574 J473 non-regression and compiled J804 DTB check

GX-ROWS booted the single-PR kernel from
`9013b88c2017216ba79d27e6366961f649d774e5` on J473 (M2, T8112)
using a guarded one-shot with a matched J473 DTB. The boot loaded
appledrm and passed the six-context GPU test, 16-dispatch compute
test and 12-second s2idle cycle. Both the trial and restored saved
boot reported zero failed units. The trial reported zero kernel faults.

Decompiling the target J804 DTB (`44dddfc14533` SHA-256 prefix)
confirmed its DCP, display-subsystem and display DMA nodes. The
physical J804 run applies to the earlier source listed below.
Native J804 verification at `9013b88c` remains open.

[Exact-head smoke and DTB receipt](https://github.com/aurora-silicon/linux/pull/4574#issuecomment-7513210208)

[Single-PR kernel build](https://github.com/aurora-silicon/cloud-build/actions/runs/48018807696)

[Earlier physical J804 report](../j804/20261208-linux4574-0c4ed2d0-dcp-dart.md)
