# llama.cpp #25 and #26 on four Apple GPU generations

GX-ROWS ran the exact-head arm64 release builds with the Borealis Vulkan backend on J413 (G14G), J615 (G15G), J713 (G16G) and J700 (G17P). J700 used Mesa `932669a560` and the other three used Mesa `d1c183b2c3`. No machine rebooted or logged a new GPU fault.

- #25, `025d91d4ccb7d9a2cd96ec66d04384cc0c2358b4`: each board passed 127/127 q4_K MUL_MAT cases and 114/114 q4_K MUL_MAT_ID cases.
- #26, `46bb3d54b6a2986621c43a2c7e16b4edba5e554d`: each board passed 818/818 RMS_NORM and 1,311/1,311 combined ROPE, ROPE_BACK and ROPE_SET_ROWS cases on the 32-wide subgroup path.

[#25 hardware report](https://github.com/aurora-silicon/llama.cpp/pull/25#issuecomment-7498117977) · [#26 hardware report](https://github.com/aurora-silicon/llama.cpp/pull/26#issuecomment-7498118679)
