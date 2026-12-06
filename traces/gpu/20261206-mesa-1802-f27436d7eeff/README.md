# mesa#1802 (`f27436d7eeffc97ee64c46c96f9833a8ede81275`) 2-family bare-metal overlay validation

- **PR**: `aurora-silicon/mesa#1802` (agx: fix cond-sink dominance, unreachable guards, speculative proof, and FTZ bias in agx_nir_opt_guard_chains)
- **Exact head**: `f27436d7eeffc97ee64c46c96f9833a8ede81275`
- **Artifact**: `aurora-silicon/cloud-build` run `47592548465` (`mesa-overlay-f27436d7eeff-fc45-aarch64.tar.zst`)
- **Tainted**: no (our own bare-metal gpubench-vk & Gallium EGL/GLES3 measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`)**: PASS (`j700.log`, Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`, `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040` / `G16S B1`)**: PASS (`j616s.log`, Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`; Gallium surfaceless EGL/GLES 3.2 `OpenGL ES 3.2 Mesa 26.3.0-devel (git-f27436d7ee)` with staged `libgallium-26.3.0-devel.so` verified in `/proc/self/maps`; `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
