# Mesa #2115 three-family Vulkan barrier regression

GX-ROWS tested exact `b00f3f646a1018a487ade3f9d417f398ec2798ab` using
an ARM64 Fedora 45 overlay from GitHub Actions run 48046339016. The
archive matched SHA-256
`00af09c98e547771e579fc7df707369a1bf490f4451b1cd6fa4a156e0f432d21`.
The Mesa version string identified the tested revision and the test
process mapped the overlay's `libvulkan_asahi.so`.

The native tests passed in normal and forced-spill modes on J700
(A18 Pro G17P B1), J616s (M4 Pro G16S B1 renderer identity), and J473
(M2 G14G B0). Each passed the 32-step SSBO barrier chain, eight image
store-to-load iterations through a broad barrier, and offscreen
framebuffer readback. The tester observed zero new GPU faults. The
machines did not reboot for the overlay test.

This record covers GX-ROWS's work. The contributor's native J614s
SSBO-to-UBO flush-count comparison and the separate lab full-barrier
comparison have their own reports. The exact Mesa source identifies
supported native T6040 devices internally as G17P even when their raw
renderer identity reads G16S.

[Exact overlay and three-machine native receipt](https://github.com/aurora-silicon/mesa/pull/2115#issuecomment-7515217509)

[Separate full-barrier comparison](https://github.com/aurora-silicon/mesa/pull/2115#issuecomment-7515225634)

[Exact device mapping](https://github.com/aurora-silicon/mesa/blob/b00f3f646a1018a487ade3f9d417f398ec2798ab/src/asahi/lib/agx_chip.c#L175-L236)
