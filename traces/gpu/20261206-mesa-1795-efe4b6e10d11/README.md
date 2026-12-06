# mesa#1795 (`efe4b6e10d11741155c308f9a8181e13e1c999fc`) 2-family bare-metal overlay validation

- **PR**: `aurora-silicon/mesa#1795` (`borealis: fix cube-array coords, null deref, bit-size, LOD, and format guards in image-store forwarding`)
- **Exact head**: `efe4b6e10d11741155c308f9a8181e13e1c999fc`
- **Artifact**: `aurora-silicon/cloud-build` run `47589662804` (`mesa-overlay-efe4b6e10d11-fc45-aarch64.tar.zst`)
- **Tainted**: no (our own bare-metal gpubench-vk & Gallium EGL/GLES3 measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`)**: PASS (`j700.log`, `render.light` d1 `144.26 us/submit` / d4 `33.47 us/submit`, `render.heavy` d4 `523.01 us/submit` `63.44 Gpix/s`, `compute.edge` d4 `730.99 us/submit` `crc=27c79e6d valid=true`, `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040` / `G16S B1`)**: PASS (`j616s.log`, `render.light` d1 `114.73 us/submit` / d4 `32.08 us/submit`, `render.heavy` d4 `127.42 us/submit` `260.38 Gpix/s`, `compute.edge` d4 `168.24 us/submit` `12325.48 Mpix/s` `crc=27c79e6d valid=true`; Gallium surfaceless EGL/GLES 3.2 `OpenGL ES 3.2 Mesa 26.3.0-devel (git-efe4b6e10d)` with staged `libgallium-26.3.0-devel.so` verified in `/proc/self/maps`; `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
