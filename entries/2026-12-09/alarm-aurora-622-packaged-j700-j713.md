# alarm-aurora#622 — Exact-head packaged `vulkan-aurora` 2-family Vulkan GPU verification (`J700` + `J713`)

- **Repo / PR:** `aurora-silicon/alarm-aurora#622`
- **Exact head:** `75be5eb48c896a465106e60c9e30cb32f949314a`
- **CI artifact:** run `48198692298` `vulkan-aurora-1_26.3.0_devel.202612090005.ed8956b9e02-1-aarch64.pkg.tar.xz` (`c04a42e4cf88fa73`), `libvulkan_asahi.so` (`9121c1ad6309576b`)
- **PR receipt:** https://github.com/aurora-silicon/alarm-aurora/pull/622#issuecomment-7538997091
- **Trace dir:** `traces/gpu/20261209-trb-alarm622-pkg/` (`tainted: no`)

## Results
- **J700** (`apple,j700,apple,t8140`, A18 Pro `G17P B1`, `boot_id` `5d982e94`): exact packaged `Mesa 26.3.0-devel (git-ed8956b9e0)` verified via `/proc/self/maps` + `vkGetPhysicalDeviceProperties2`; `vk_extr2` 512/512 + `test_extr_repro` 1024/1024 `BAD=0` in `NORMAL` and `AGX_MESA_DEBUG=spill`; `GPU_ERR_DELTA=0`, `Enforcing`, `failed=0`, zero reboots.
- **J713** (`apple,j713,apple,t8132`, M4 `G16G B0`, `boot_id` `444769e1`): exact packaged `Mesa 26.3.0-devel (git-ed8956b9e0)` verified via `/proc/self/maps` + `vkGetPhysicalDeviceProperties2`; `vk_extr2` 512/512 + `test_extr_repro` 1024/1024 `BAD=0` in `NORMAL` and `AGX_MESA_DEBUG=spill`; `GPU_ERR_DELTA=0`, `Enforcing`, `failed=0`, zero reboots.
