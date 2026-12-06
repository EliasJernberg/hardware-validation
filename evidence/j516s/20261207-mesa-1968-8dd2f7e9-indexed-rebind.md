# J516s Mesa #1968 indexed buffer rebinds

The [contributor's second live report](https://github.com/aurora-silicon/mesa/pull/1968#issuecomment-7464016389) identifies Mesa `8dd2f7e9421628c1dd0228269bd545e0d2609327` on J516s M3 Pro (G15S B1, kernel `7.3.0-f3822`).

Live Vulkan fast direct draw, both bind-tail modes and all ten viewport blend cases passed. The three Vulkan CTS selections passed 203 indexed-renderpass, 160 indexed dynamic-rendering and 969 multiple-attribute binding cases, for 1,332 passes and zero GPU faults.

The seven targeted Asahi suites also passed. The separate [J700 report](https://github.com/aurora-silicon/mesa/pull/1968#issuecomment-7463911343) records all six explicit rebind pixel-readback modes.
