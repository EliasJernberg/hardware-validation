# Mesa #2206 J516s full Workgroup storage limit

- Exact PR head `e54f2c0f9554e14214252785e2520bc0c5a44a3d`. J516s (G15S B1) ran the Vulkan shared-atomic probe with 32 workgroups of 256 threads and 32,768 bytes of user Workgroup storage. The author reports bit-exact results and zero GPU faults. [Test receipt](https://github.com/aurora-silicon/mesa/pull/2206#issuecomment-7538249199)
- This is the new overflow-lock case. It supplements the earlier per-family CTS subsets, which were run at a different head.
