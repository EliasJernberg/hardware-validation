# fedora-aurora#707 — Exact-head packaged F45 `mesa-aurora-vulkan-drivers` RPM 2-family Vulkan GPU verification (`J700` + `J713`)

- **Repo / PR:** `aurora-silicon/fedora-aurora#707`
- **Exact head:** `a120349672cb8a6edc01cb4ecf218b31bf219510`
- **CI RPM artifact:** run `48198682426` `mesa-aurora-vulkan-drivers-26.3.0-43.fc45.aurora.aarch64.rpm` (`285b1ac358b4ce97`), `libvulkan_asahi.so` (`1ad58e29cae5b0b7`)
- **PR receipt:** https://github.com/aurora-silicon/fedora-aurora/pull/707#issuecomment-7540539829
- **Trace dir:** `traces/gpu/20261209-trb-fedora707-rpm/` (`tainted: no`)

## Results
- **J700** (`apple,j700,apple,t8140`, A18 Pro `G17P B1`, `boot_id` `e68e6082`): exact packaged F45 RPM `Mesa 26.3.0-devel (git-ed8956b9e0)` verified via `/proc/self/maps` + `vkGetPhysicalDeviceProperties2`; `vk_extr2` 512/512 + `test_extr_repro` 1024/1024 `BAD=0` in `NORMAL` and `AGX_MESA_DEBUG=spill`; `GPU_ERR_DELTA=0`, `Enforcing`, `failed=0`, zero reboot.
- **J713** (`apple,j713,apple,t8132`, M4 `G16G B0`, `boot_id` `22525af8`): exact packaged F45 RPM `Mesa 26.3.0-devel (git-ed8956b9e0)` verified via `/proc/self/maps` + `vkGetPhysicalDeviceProperties2`; `vk_extr2` 512/512 + `test_extr_repro` 1024/1024 `BAD=0` in `NORMAL` and `AGX_MESA_DEBUG=spill`; `GPU_ERR_DELTA=0`, `Enforcing`, `failed=0`, zero reboot.
