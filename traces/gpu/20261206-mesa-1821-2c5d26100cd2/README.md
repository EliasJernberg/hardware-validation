# mesa#1821 (`2c5d26100cd229290db1a69d556ae543348f1416`) bare-metal F45 overlay validation

- **PR**: `aurora-silicon/mesa#1821` (agx: guard body phis, unreachable blocks, and continue constructs in factor_loop_mac)
- **Exact head**: `2c5d26100cd229290db1a69d556ae543348f1416`
- **Artifact**: `aurora-silicon/cloud-build` run `47604291095` (`mesa-overlay-2c5d26100cd2-fc45-aarch64.tar.zst`)
- **Binary SHA-256**: `libvulkan_asahi.so=7cd1764c716347d1056bb1db8a3e19133929ff54c361ba1d960d8fce785590e9`, `libgallium=daadeb38f33e5e174f5ce2f409c7a00b1646b6c13e5c3dfe6b8d11bf5294c4ef`
- **Tainted**: no (our own bare-metal `gpubench-vk` & Gallium surfaceless EGL/GLES3 measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040` / `G16S B1`)**: PASS (`j616s.log`, Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`; Gallium surfaceless EGL/GLES 3.2 `OpenGL ES 3.2 Mesa 26.3.0-devel (git-2c5d26100c)` with staged libs verified in `/proc/self/maps`; `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
