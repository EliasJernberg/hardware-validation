# 20261209-trb-mesa2187

- **What it is:** Controlled A/B Borealis Vulkan hardware verification for `aurora-silicon/mesa#2187` (`borealis: expose VK_KHR_maintenance9 image2DViewOf3DSparse`, exact head `5258bea52665a872fd1e86f27ade4bdf32239fad`, overlay build run `48192791723`, `mesa-overlay-5258bea52665-fc45-aarch64.tar.zst` sha256 `3e3cf1637b4bbbdb581265bf810ce56a7b18481239a1909b6b9ef8bbdf1ec517`, `libvulkan_asahi.so` sha256 `f4da885f9b5c685d7e3fbb18512f60cfae22999d70eeae731f88a309eb9775d1`).
- **How it was captured:** Zero-reboot userspace overlay verification on two distinct Apple Silicon GPU families:
  1. `J713` (`MacBook Air 13" M4`, `T8132`, `G16G B0`): stock `image2DViewOf3DSparse=0` + `formatQuery=VK_ERROR_FORMAT_NOT_SUPPORTED` -> overlay `image2DViewOf3DSparse=1` + `formatQuery=VK_SUCCESS`, 2D sparse+`2D_ARRAY_COMPATIBLE` still rejected, `128x128x4` `R32_UINT` sparse 3D image (`SPARSE_BINDING | SPARSE_RESIDENCY | 2D_ARRAY_COMPATIBLE`) bound via `vkQueueBindSparse`, `VK_IMAGE_VIEW_TYPE_2D` + `VK_IMAGE_VIEW_TYPE_2D_ARRAY` views created, 65,536/65,536 texels round-tripped `BAD=0`, `GPU_ERR_DELTA=0`.
  2. `K114s` (`MacBook Pro 14" M5 Pro`, `T6050`, `G17S B1`): stock `sparseBinding=1 sparseResidency3D=1 image2DViewOf3DSparse=0` + `formatQuery=-11` -> overlay `image2DViewOf3DSparse=1` + `formatQuery=0`, 2D rejection OK, `2D` + `2D_ARRAY` views OK, 65,536/65,536 texels `BAD=0`, `GPU_ERR_DELTA=0`.
- **Who uses it:** `aurora-silicon/mesa#2187`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
