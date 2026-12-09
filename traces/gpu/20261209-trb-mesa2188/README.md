# 20261209-trb-mesa2188

- **What it is:** Controlled A/B Borealis Vulkan hardware verification for `aurora-silicon/mesa#2188` (`borealis: expose VK_EXT_depth_bias_control floatRepresentation`, exact head `58b8e1e0e55168e1a2f13d3ef6ff611e95914a7b`, overlay build run `48192257335`, `mesa-overlay-58b8e1e0e551-fc45-aarch64.tar.zst` sha256 `227e6f16a729a46be2d8ce4420b78c1e2d2f03b18674d3ebdcaf86f4075cc022`, `libvulkan_asahi.so` sha256 `af90205968ae019e9f6a5f6419a3e05048104517228b88ec59951c143b4f7ded`).
- **How it was captured:** Zero-reboot userspace overlay verification on two distinct Apple Silicon GPU families:
  1. `K114s` (`MacBook Pro 14" M5 Pro`, `T6050`, `G17S B1`): stock `floatRepresentation=0` negative gate -> overlay `floatRepresentation=1` (`D32_SFLOAT` + `D16_UNORM` `VK_DEPTH_BIAS_REPRESENTATION_FLOAT_EXT` at `+0.125`/`+0.250` vs `LEAST_REPRESENTABLE_VALUE_FORMAT_EXT` `0.0`, `BAD=0`, `NORMAL` and `AGX_MESA_DEBUG=spill`, `GPU_ERR_DELTA=0`).
  2. `J700` (`MacBook Neo A18 Pro`, `T8140`, `G17P B1`): stock `floatRepresentation=0` negative gate -> overlay `floatRepresentation=1` (`D32_SFLOAT` + `D16_UNORM`, `BAD=0`, `NORMAL` and `AGX_MESA_DEBUG=spill`, `GPU_ERR_DELTA=0`).
- **Who uses it:** `aurora-silicon/mesa#2188`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
