# Mesa #1745 overlay smoke at 0e715781

The lab reports identify Mesa `0e7157819f9af6495a0ce95c69222dd139986f2a` and kernel `7.3.0-f5f6446c0265` on all four machines. The F45 test verified the mapped Gallium and Borealis libraries in `/proc/self/maps`. The F44/F45 Vulkan smoke used a single ICD manifest pointing to the trial Borealis library. All machines reported SELinux Enforcing and zero failed units. [F45 graphics receipt](https://github.com/aurora-silicon/mesa/pull/1745#issuecomment-7444224074), [F44/F45 Vulkan receipt](https://github.com/aurora-silicon/mesa/pull/1745#issuecomment-7444277220).

| Board and GPU | GLES 3.2 FBO / Vulkan probe | Borealis render and compute |
| --- | --- | --- |
| J473, M2 G14G B0 | FBO `[64,128,191,255]` and Vulkan 1.4.363 | |
| J616s, M4 Pro G16S B1 | FBO `[64,128,191,255]` and Vulkan 1.4.363 | Render 115.9–32.5 µs; compute 277.2 / 168.1 µs; 10/10 clients; zero added GPU faults |
| J700, A18 Pro G17P B1 | | Render 143.8–27.6 µs; compute 814.3 / 686.8 µs; 10/10 clients; zero added GPU faults |
| J316s, M1 Pro G13S C0 | | Render 328.9–45.7 µs; compute 1,073.0 / 252.5 µs; 10/10 clients; zero added GPU faults |

All three compute runs reported CRC `27c79e6d`; the two F45 graphics smoke runs report matching FBO readbacks and clean cleanup. The affected Gen10 null and mutable descriptor workload remains outstanding. [Mesa #1745](https://github.com/aurora-silicon/mesa/pull/1745).
