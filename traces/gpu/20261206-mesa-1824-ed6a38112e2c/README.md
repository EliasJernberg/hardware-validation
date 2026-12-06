# mesa#1824 (`ed6a38112e2c790e20695195f2dde26790e9dd49`) exact-head `j700` bare-metal overlay validation

- **PR**: `aurora-silicon/mesa#1824` (`gallium/asahi: fix fence EINTR retries, errno ETIME handling, pool zero-poisoning, reset delivery, and invalid-arg guards`)
- **Exact head**: `ed6a38112e2c790e20695195f2dde26790e9dd49`
- **Artifact**: `aurora-silicon/cloud-build` run `47605648431` (`mesa-overlay-ed6a38112e2c-fc45-aarch64.tar.zst`)
- **Binary SHA-256**: `libvulkan_asahi.so=cd8917595dcf52b677fd08d5b71bc5aa9a535984efcde2bd147f1aa1a46f628a`, `libgallium=843896877692dcad2f2cc8ee9305f638b1433b177882b85764b4e81e31ed798a`
- **Tainted**: no (our own bare-metal `gpubench-vk` measurements)
- **Lane**: `TEST-ROWS-B`

## Results
- **`j700` (MacBook Neo, A18 Pro `T8140` / `G17P B1`)**: PASS (`j700.log`, zero-reboot Borealis Vulkan `render.light` d1/d4, `render.heavy` d4, `compute.edge` d4 `crc=27c79e6d valid=true`, `DMESG_FAULT_DELTA=0`, `SELINUX=Enforcing`, `FAILED_UNITS=0`). Note: `j700` is Fedora 44 so F45 `libgallium` EGL/GLES3 check is deferred to an F45 Mac (`j616s`/`j713`); pairs with `DjDeveloperr`'s exact-head J773g M4 Gallium row.
