# 20261209-trb-mesa2189

- **What it is:** Controlled A/B 3-family Borealis Vulkan hardware verification for `aurora-silicon/mesa#2189` (`borealis: expose VK_EXT_sample_locations variableSampleLocations on AGX3`, exact head `e1ff3e4dbbcdb892457851927ecbf275c0041449`, overlay build run `48195349338`, `mesa-overlay-e1ff3e4dbbcd-fc45-aarch64.tar.zst` sha256 `8aba17263a48bbb64f45f4d193b7cdcf94c88db7c115a8bb538edcaa559d725c`, `libvulkan_asahi.so` sha256 `f46e3ae441da354f615cbe1fa507c8d6c556370b0f2f7a38cc9da62cba8c9b1e`).
- **How it was captured:** Zero-reboot userspace overlay verification on three distinct Apple Silicon GPU families:
  1. `K114s` (`MacBook Pro 14" M5 Pro`, `T6050`, `G17S B1`): stock `variableSampleLocations=0` negative gate -> overlay `variableSampleLocations=1`, mid-render-pass dynamic `vkCmdSetSampleLocationsEXT` switching 4x MSAA sample positions between left/right halves (`left=(64,191) right=(191,64) BAD=0`) in both `NORMAL` and `AGX_MESA_DEBUG=spill`, `GPU_ERR_DELTA=0`.
  2. `J713` (`MacBook Air 13" M4`, `T8132`, `G16G B0`): stock `0` -> overlay `1`, `left=(64,191) right=(191,64) BAD=0` (`NORMAL` + `spill`), `GPU_ERR_DELTA=0`.
  3. `J700` (`MacBook Neo A18 Pro`, `T8140`, `G17P B1`): stock `0` -> overlay `1`, `left=(64,191) right=(191,64) BAD=0` (`NORMAL` + `spill`), `GPU_ERR_DELTA=0`.
- **Who uses it:** `aurora-silicon/mesa#2189`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
