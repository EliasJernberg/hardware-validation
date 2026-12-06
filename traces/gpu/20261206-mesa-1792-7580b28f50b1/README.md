# mesa#1792 (`7580b28f50b145a17ec14207e488a5fc11c6dd44`) 2-family bare-metal overlay validation

- **PR**: `aurora-silicon/mesa#1792` (`agx: extract scalar bitpack conditions and guard preheaders in agx_nir_opt_const_loop_unroll`)
- **Exact head**: `7580b28f50b145a17ec14207e488a5fc11c6dd44`
- **Artifact**: `aurora-silicon/cloud-build` run `47586546094` (`mesa-overlay-7580b28f50b1-fc45-aarch64.tar.zst`)
- **Tainted**: no (our own bare-metal gpubench-vk & Gallium EGL/GLES3 measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`)**: PASS (`j700.log`, Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`, `DMESG_FAULT_DELTA=0`).
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040` / `G16S B1`)**: PASS (`j616s.log`, Borealis Vulkan `render.light` d1 `115.31 us/submit` / d4 `32.54 us/submit`, `render.heavy` d4 `127.49 us/submit` `260.25 Gpix/s`, `compute.edge` d4 `156.64 us/submit` `13237.86 Mpix/s` `crc=27c79e6d valid=true`; Gallium surfaceless EGL/GLES 3.2 `OpenGL ES 3.2 Mesa 26.3.0-devel (git-7580b28f50)` with staged `libgallium-26.3.0-devel.so` verified in `/proc/self/maps`; `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
