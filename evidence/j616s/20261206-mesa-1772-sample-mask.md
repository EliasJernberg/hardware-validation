# Mesa #1772 Borealis smoke on J616s

The J616s M4 Pro with G16S B1 loaded Borealis reported as exact
`ee89bae2846f945457d2a93885c7c3e24b8557b4` from cloud run `47578516703`,
on the saved F45 kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`.
The render workload passed. Compute passed with CRC `27c79e6d` and all
ten short-lived Vulkan clients passed. SELinux was Enforcing, with no
new GPU faults or failed units. This is a general render and compute smoke
row. The parallel J700 record contains the directed discard and sample-mask
tests.

[Exact merge and two-family smoke report](https://github.com/aurora-silicon/mesa/pull/1772#issuecomment-7447096381).
