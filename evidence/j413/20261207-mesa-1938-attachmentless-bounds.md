# Mesa #1938 attachmentless vertex rendering on J413

The contributor tested exact head `f8e9c3b125b78cbef331e72a24a7a17849c69b22` on J413 (M2, T8112, G14G B0) with Linux `7.3.0`, 16 KiB pages and firmware 27.2. Vulkan reported the head as `Mesa 26.3.0-devel (git-f8e9c3b125)`.

The 16384 × 16384 × 2048 attachmentless render passed five runs. One vertex draw produced 4,096 of 4,096 expected fragments and four vertex draws produced 16,384 of 16,384, with zero GPU faults, range errors or DRM warnings. The contributor reported 266 Asahi tests passed, zero failures and two skips. The base driver `932669a560` passed both vertex cases across three runs.

This hardware lacks `VK_EXT_mesh_shader`, so this is a vertex-path regression result.

[Exact-head overlay report](https://github.com/aurora-silicon/mesa/pull/1938#issuecomment-7458498223)
