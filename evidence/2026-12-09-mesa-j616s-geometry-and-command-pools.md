# J616s Mesa geometry and command-pool checks

These are separate exact-head trials reported on J616s with kernel `7.3.0-m4.267`. All four reports recorded zero Meson failures, three skips and zero GPU recoveries. Tainted evidence: no.

| PR | Tested head | Native results |
| --- | --- | --- |
| [Mesa #2148](https://github.com/aurora-silicon/mesa/pull/2148) | `14777f7209517f435e8f74f991fa8bbaa039ef9c` | 529 Meson passes. Three alternating indirect-mesh runs measured 359.0 versus 359.9 microseconds GPU time on the baseline. |
| [Mesa #2150](https://github.com/aurora-silicon/mesa/pull/2150) | `a807968f6dd13d077a3042b3ec0bfaae5617d06b` | 528 Meson passes and 392/392 GLES3. In the 1,024-pool Vulkan probe, kernel-resident memory fell from 1,132.5 to 100.5 MiB. Vulkan reported 100.1 MiB, falling to 7.6 MiB after pool destruction. |
| [Mesa #2151](https://github.com/aurora-silicon/mesa/pull/2151) | `6af8ac1c1410f91d814d985a8a5290d410034c41` | 528 Meson passes. Vulkan geometry reported 182 passes and 18 unsupported with matching baseline outcomes. The pixel-verified 64-draw batch measured 50.0 versus 274.0 microseconds for direct draws and 459.9 versus 836.2 for indirect draws. |
| [Mesa #2153](https://github.com/aurora-silicon/mesa/pull/2153) | `7998272a2eef051d65f69c79d7e111b6af7c54a0` | 528 Meson passes and 11/11 indirect-mesh tests. The mesh CTS reported 26,634 passes and 1,384 unsupported with no new differences outside the known `in_out.with_i16` set. The reported indirect-mesh benchmark reduced GPU time by 13.1–15.7%. |

## Mesa #2151 geometry on J473, J700 and J773g

The exact `6af8ac1c1410f91d814d985a8a5290d410034c41` Fedora 45 overlay passed 16/16 geometry tiles in each normal and forced-spill arm. J473 tested Gallium and Borealis and J700 tested Borealis, with no new GPU faults. [J473 and J700 readback](https://github.com/aurora-silicon/mesa/pull/2151#issuecomment-7527959767)

Separate exact-head Vulkan CTS runs recorded 181 passes and 18 unsupported on J700, and 143 passes and 18 unsupported on J773g. Both reported zero failures and zero GPU errors. The signed squash preserves all five reviewed file blobs. [J700 CTS](https://github.com/aurora-silicon/mesa/pull/2151#issuecomment-7527694883) · [J773g CTS](https://github.com/aurora-silicon/mesa/pull/2151#issuecomment-7527734374) · [Landed commit](https://github.com/aurora-silicon/mesa/commit/38fa7afefd378e8e44d3ed0b2c87d15b094586aa)
