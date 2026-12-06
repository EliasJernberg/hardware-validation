# Mesa #1787 on j316s

The exact `9d3539b14038e3ae45b699c6f5e07b6f5666102f` Borealis overlay from build 47584802139 passed `render.light` at depths 1–64 and `compute.edge` with valid CRC `27c79e6d`. All ten short Vulkan clients passed and the GPU/DRM error delta was zero. The saved kernel remained running with SELinux Enforcing. These are general render and compute checks.

[Exact native report](https://github.com/aurora-silicon/mesa/pull/1787#issuecomment-7448044724)
