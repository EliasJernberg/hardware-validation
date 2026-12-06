# mesa#1823 (`27ce5815e16145099874e6a3e285205ba69d116f`) bare-metal F45 overlay validation

- **PR**: `aurora-silicon/mesa#1823` (borealis: guard calls, floor overflow, shared derefs, SCS barriers, and nulls in root-size and workgroup coalescing)
- **Exact head**: `27ce5815e16145099874e6a3e285205ba69d116f`
- **Artifact**: `aurora-silicon/cloud-build` run `47604566798` (`mesa-overlay-27ce5815e161-fc45-aarch64.tar.zst`)
- **Binary SHA-256**: `libvulkan_asahi.so=5a2b7bdffc88e47e62aec87f02738bea91afb99f0a32cfb6c365d56b92f911d2`, `libgallium=30aabce121a163d56178a9a32dd33ff7c19919d74d7b2dfecd54b4fdc0bea0c5`
- **Tainted**: no (our own bare-metal `gpubench-vk` & Gallium surfaceless EGL/GLES3 measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j616s` (MacBook Pro 16" M4 Pro, `T6040` / `G16S B1`)**: PASS (`j616s.log`, Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`; Gallium surfaceless EGL/GLES 3.2 `OpenGL ES 3.2 Mesa 26.3.0-devel (git-27ce5815e1)` with staged libs verified in `/proc/self/maps`; `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`).
