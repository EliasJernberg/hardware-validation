# Mesa #2118 early depth writes on J700 and J473

GX-ROWS ran exact `5e908e92809c8cb65129b9d18737ddfd95c2419e` on J700
(A18 Pro G17P B1) and J473 (M2 G14G B0) using a Fedora 45 ARM64
userspace overlay from run 48050970859. The archive matched SHA-256
`f46cd737593b13ad6fc1d4520b85cfb4c3147abeb2cc931520c74258e7c7edf1`.
The test process mapped the overlay's `libvulkan_asahi.so` and the Mesa
version identified the tested commit.

The depth and occlusion check used `GL_DEPTH_COMPONENT24`, `GL_LESS`,
and a center fragment depth override. The left, center and right pixel
readbacks matched `[40, 200, 60, 255]`, `[230, 50, 50, 255]` and
`[50, 90, 220, 255]`. The separate 32-step SSBO chain was bit-exact.
Both tests passed in normal and forced-spill modes on both hosts, with
zero new GPU faults and no reboots. J700 exercises the target GPU.

[Exact-head depth and compute results](https://github.com/aurora-silicon/mesa/pull/2118#issuecomment-7515954798)

[Separate J700 and K114s smoke results](https://github.com/aurora-silicon/mesa/pull/2118#issuecomment-7515921549)
