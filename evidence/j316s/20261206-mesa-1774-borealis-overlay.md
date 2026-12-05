# Mesa #1774 Borealis overlay smoke on j316s

The native Fedora 45 arm64 Borealis overlay reported Mesa `f1f850e0598a7984341c1957c5d3ace44833cabb` on j316s. The saved Edge kernel stayed running with SELinux Enforcing. Vulkan `render.light` passed at depths 1–64, `compute.edge` reported a valid CRC of `27c79e6d`, all 10 short clients passed and the GPU/DRM error delta was zero. These were general render and compute checks. The J700 comparison covers host acceleration-structure commands directly.

[Native report](https://github.com/aurora-silicon/mesa/pull/1774#issuecomment-7447444462) · [Exact overlay build](https://github.com/aurora-silicon/cloud-build/actions/runs/47581021369)
