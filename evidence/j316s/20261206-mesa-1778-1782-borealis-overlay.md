# Mesa #1778 and #1782 Borealis overlay smoke on j316s

Core reported a native Fedora 45 arm64 Borealis Vulkan overlay pass on j316s for both exact builds below. Each used the saved Edge kernel with SELinux Enforcing and passed `render.light` at depths 1–64 and `compute.edge` with valid CRC `27c79e6d`. Each passed 10/10 short-lived Vulkan clients and recorded zero new GPU/DRM errors. These workloads cover general render and compute smoke.

| PR | Mesa head | Overlay build | Native report |
| --- | --- | --- | --- |
| #1778 | `ff687b3d59dcc452afeff85f11ec255164e75064` | [47582547769](https://github.com/aurora-silicon/cloud-build/actions/runs/47582547769) | [J316s and J473](https://github.com/aurora-silicon/mesa/pull/1778#issuecomment-7447709555) |
| #1782 | `279955a6e1f63883afd8e4b007eeaa2d7d12c7a8` | [47582548666](https://github.com/aurora-silicon/cloud-build/actions/runs/47582548666) | [J316s and J473](https://github.com/aurora-silicon/mesa/pull/1782#issuecomment-7447709845) |
