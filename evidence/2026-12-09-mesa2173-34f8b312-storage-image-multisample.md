# Mesa #2173 native storage image multisample feature query

GX-ROWS tested exact Mesa head `34f8b312d8e1554fbe55962a49ffda70bf20d579` with the Fedora 45 aarch64 overlay. REVIEW8 verified the published overlay checksum `8e039b0f3e283d0151060964abba2175ca7905697d9e5461e2f0db8021fb8af8` against the downloaded artifact and the recorded test manifest. [Native receipt](https://github.com/aurora-silicon/mesa/pull/2173#issuecomment-7534233983) [Overlay artifact](https://github.com/aurora-silicon/mesa/actions/runs/48176586732/artifacts/16227813188)

| Machine | GPU | Kernel and boot ID prefix | Normal | Spill |
| --- | --- | --- | --- | --- |
| J700 | A18 Pro, G17P B1 | `7.3.0-669c36d9743b`, `3857c758` | Pass | Pass |
| J713 | M4, G16G B0 | `7.3.0-669c36d9743b`, `af921e34` | Pass | Pass |

All four runs reported `shaderStorageImageMultisample=1` through `vkGetPhysicalDeviceFeatures` and verified that the overlay `libvulkan_asahi.so` was mapped. Each device reported zero new GPU faults and kept its current boot. This row covers native Vulkan feature advertisement in the two tested AGX3 GPU families.
