# Mesa #1982 J614s mesh shader readback

- Mesa revision: `4a493459c31c244c9fb95ba5773ac3f065090738`.
- Target: J614s M4 Pro (G16S B1). The author reports 332 Asahi passes, three skips and zero failures.
- Live Vulkan mesh tests passed pixel readback for direct grid and push changes, NumWorkGroups, indirect multi-draw with DrawID, the two-launch split draw, pipeline state updates, and interleaved vertex and mesh draws. No GPU faults were reported.
- P-core recording versus Mesa `208db6d4bef`: same-grid dispatch 1011.8 to 99.9 ns, variable grid 1012.5 to 220.6 ns, and single indirect 10028.2 to 2280.5 ns. Uncached 32-pipeline creation was 111.54 to 86.89 ms.
- Scope: tester-reported exact J614s mesh performance and readback.
- Source: https://github.com/aurora-silicon/mesa/pull/1982#issuecomment-7465441839
