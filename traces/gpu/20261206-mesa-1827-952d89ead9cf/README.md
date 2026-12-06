# mesa#1827 (`952d89ead9cf35751bce400a81ab0bedd91efbd6`) exact-head `k114s` (M5 Pro) zero-reboot overlay validation

- **PR**: `aurora-silicon/mesa#1827` (gallium/asahi: fix sysval stage bounds, SSBO offsets, index wrap/truncation, and range layout)
- **Exact head**: `952d89ead9cf35751bce400a81ab0bedd91efbd6`
- **Artifact**: `aurora-silicon/cloud-build` run `47608013688` (`mesa-overlay-952d89ead9cf-fc45-aarch64.tar.zst`)
- **Binary SHA-256**: `libvulkan_asahi.so=d91c7b3779954af3d30691ac922724aac30d863f722ed6a5121eca9dec598c16`, `libgallium=f18461a2576b11a1364a898a35c2dd50ce18669cdb00a40f468b6d6b3f5bf09c`
- **Tainted**: no (our own bare-metal `gpubench-vk` measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`k114s` (MacBook Pro 14" M5 Pro OLED, `T6050` / `G17S`)**: PASS (`k114s.log`, zero-reboot Borealis Vulkan `render.light` d1 `130.21 us/submit` / d4 `29.91 us/submit`, `render.heavy` d4 `123.76 us/submit`, `compute.edge` d4 `141.96 us/submit` `crc=27c79e6d valid=true`, `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`, no reboot / no sleep).
