# Mesa #1958 command-buffer paths on J613

- Mesa revision: `c64d058f700bb2765027ddba9dcfcb26689bcc23`.
- Target: J613 13-inch MacBook Air M3 (T8122, G15G C0), Linux 7.3.0, Borealis Mesa 26.3.0-devel, Vulkan 1.4.363.
- Build: tester-reported SHA-256 of libvulkan_asahi.so is `de90a37231f479d6426cae2993c4d75fe18438940d3b59214b3fd59ec8c6c7e7`.
- Result: Asahi suite 270 pass, two skip, zero failures. LinearAlloc 7/7. The focused live harness passed 64/64 iterations in normal mode and 32/32 in verify mode. It covered secondary dynamic rendering, sparse command-pool resets after queue overflow, descriptor updates in compute and graphics, and mapped-memory flush and invalidate with readback. The benchmark checks passed and the tester reported zero GPU faults, resets or IOMMU faults.
- Scope: exact Mesa overlay on G15G. The forward merge also has a G17P launch-matcher adaptation, reviewed in source.
- Source: https://github.com/aurora-silicon/mesa/pull/1958#issuecomment-7464851002
