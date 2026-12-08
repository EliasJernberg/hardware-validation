# Mesa #2114 three-family Vulkan buffer bounds and rendering

GX-ROWS ran native Fedora 45 Vulkan tests with the exact
`25fdd24bf0399224633d37018706757162f66183` overlay from GitHub Actions
run 48046331815. The overlay archive matched SHA-256
`24fc8e4860d60d82d50b9f8b0c9265f4d00886a043c3db24b38350ec36b9adb3`.
The Mesa version string named this revision and the running test
process mapped the overlay's `libvulkan_asahi.so`.

| Mac | GPU | Normal | Forced spilling | New GPU faults |
| --- | --- | --- | --- | ---: |
| J473 | M2 G14G B0 | PASS | PASS | 0 |
| J616s | M4 Pro G16S B1 | PASS | PASS | 0 |
| J700 | A18 Pro G17P B1 | PASS | PASS | 0 |

In both modes on all three machines, the 32-step chained SSBO and
multi-window staggered offset reads matched their expected bit patterns.
Offscreen framebuffer readback returned `[64, 128, 191, 255]` in every
case. The tests ran from an overlay without rebooting the hosts.

[Exact-head native hardware matrix](https://github.com/aurora-silicon/mesa/pull/2114#issuecomment-7515115140)

[Source overlay build](https://github.com/aurora-silicon/mesa/actions/runs/48046331815)
