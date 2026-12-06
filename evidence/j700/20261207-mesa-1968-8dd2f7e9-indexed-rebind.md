# J700 Mesa #1968 indexed buffer rebinds

The [contributor report](https://github.com/aurora-silicon/mesa/pull/1968#issuecomment-7463911343) identifies Mesa `8dd2f7e9421628c1dd0228269bd545e0d2609327` on the MacBook Neo J700 (A18 Pro, G17P B1, kernel `7.3.0-7-1-ARCH`).

Live Vulkan pixel readbacks passed in all six indexed modes: plain, index-buffer rebind, vertex-buffer rebind, both buffer rebinds, both rebinds with push constants, and dynamic-buffer rebind. Live fast direct draw, bind-tail with and without VS-only push, and all ten viewport blend subcases passed.

The separate Asahi unit and DRM shim run passed 330 cases with zero failures and three skips. The G17P shim accepted all twelve command streams across the six draw modes. The live result covers J700.
