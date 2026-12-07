# Mesa #2091 and #2092 overlay regression tests

The contributor reports the following exact-revision Fedora 45 overlay tests. On each listed Mac, 64 of 64 loop-phi compute checks were bit-exact, framebuffer readback passed in normal and forced-spill modes, and no GPU faults were reported.

| Mesa revision | Tested Macs and renderers | Overlay |
| --- | --- | --- |
| [#2091 `e5934b72cb68`](https://github.com/aurora-silicon/mesa/pull/2091#issuecomment-7493127423) | J615 G15G, J473 G14G, J413 G14G | [47897356580](https://github.com/aurora-silicon/mesa/actions/runs/47897356580) |
| [#2092 `750235ee0e82`](https://github.com/aurora-silicon/mesa/pull/2092#issuecomment-7492830683) | J615 G15G, J473 G14G, J713 G16G | [47894731057](https://github.com/aurora-silicon/mesa/actions/runs/47894731057) |

These runs cover the reported general graphics regression workload. They do not directly exercise the #2091 render-pass packing path or the #2092 AGX3C occupancy target.
