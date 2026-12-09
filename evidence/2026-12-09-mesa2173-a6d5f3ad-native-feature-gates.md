# Mesa #2173 native storage-image multisample feature gates

GX-ROWS verified the Fedora 45 overlay of exact `a6d5f3ad2e3b34fd2d78b63bc3b5e8f2638df89e` from build `48192243506`. The loaded driver hash begins `1aa437835092b072`. J700 (G17P B1, boot `e8579f58`) advertised `shaderStorageImageMultisample=1` in normal and spill modes. J473 (G14G B0, boot `1a7ffbc7`) kept the capability at `0` in both modes. All four feature-gate checks passed with zero new GPU faults and no reboot. [Normal and spill feature-gate results](https://github.com/aurora-silicon/mesa/pull/2173#issuecomment-7535891069)
