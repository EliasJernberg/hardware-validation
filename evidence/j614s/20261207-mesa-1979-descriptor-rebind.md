# Mesa #1979 J614s descriptor rebind readback

- Mesa revision: `133898fdb0618d687fc3df1f541d1740ae01c25c`.
- Target: J614s M4 Pro (G16S B1), Linux `7.3.0-9-1-ARCH).
- Reported result: the Asahi suite passed 332 with three skips and no failures. Targeted descriptor-rebind and G17P launch-cache tests passed. Live Vulkan readback passed for descriptor sets, descriptor-buffer offset and push/grid updates, and dynamic-buffer rebinds.
- The exact-head native comment reports 56.1 ns per descriptor-set rebind dispatch against 148.1 ns baseline, 56.8 ns against 169.3 ns for dynamic buffers, and 57.8 ns against 146.5 ns for descriptor-buffer offset. Plain dispatch was 9.6 ns against 9.3 ns baseline in that run.
- Scope: tester-reported exact G16S GPU and host-suite results, using the explicit hardware comment's benchmark repeat.
- Source: https://github.com/aurora-silicon/mesa/pull/1979#issuecomment-7465134130
