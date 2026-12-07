# Mesa spill and reload Vulkan overlays on J615 MacBook Air M3 (G15G C0, AGX3B)

PRQ-MESA reports these tests with the saved Linux f5f6446c kernel and Fedora 45 arm64 userspace overlays. The tests ran without a reboot. The runtime driverInfo reported the matching Mesa revision on each run.

| Mesa PR | Tested source | Overlay build | Report |
| --- | --- | --- | --- |
| #2056 | fdae1ccf049462f24500c744c8d48575feee9f8d | 47837362424 | [Exact-head run](https://github.com/aurora-silicon/mesa/pull/2056#issuecomment-7485397490) |
| #2057 | fb7086ac8f5c191895ec79c623f1d5c00a440a94 | 47839050125 | [Exact-head run](https://github.com/aurora-silicon/mesa/pull/2057#issuecomment-7485398068) |
| #2058 | 58a393181b15091f0e6a00bcb530f13918d87cc9 | 47843397039 | [Exact-head run](https://github.com/aurora-silicon/mesa/pull/2058#issuecomment-7485529531) |

All three overlays passed the normal and forced-spill gpubench-vk cases for compute.uber and render.mdi depths 1 and 4. The contributor reports matching CRCs 9963f56c and 06f8412a, zero kernel faults, SELinux enforcing and zero failed units. These overlays test the individual PR revisions and reported workloads.
