# mesa#1801 (`66b50153f2f4cbef4a738f28183bb293a3ea2d13`) 2-family bare-metal overlay validation

- **PR**: `aurora-silicon/mesa#1801` (gallium/asahi: fix sparse custom borders, G17G NaN shadow gather, and binding guards)
- **Exact head**: `66b50153f2f4cbef4a738f28183bb293a3ea2d13`
- **Artifact**: `aurora-silicon/cloud-build` run `47592526858` (`mesa-overlay-66b50153f2f4-fc45-aarch64.tar.zst`)
- **Tainted**: no (our own bare-metal gpubench-vk & Gallium EGL/GLES3 measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`)**: PASS (`j700.log`, Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`, `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040` / `G16S B1`)**: PASS (`j616s.log`, Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`; Gallium surfaceless EGL/GLES 3.2 `OpenGL ES 3.2 Mesa 26.3.0-devel (git-66b50153f2)` with staged `libgallium-26.3.0-devel.so` verified in `/proc/self/maps`; `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
