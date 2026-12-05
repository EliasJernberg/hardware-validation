# Mesa #1767 Gallium dynamic sampler LOD bias on J773g

DjDeveloperr reports same-boot Gallium testing of exact `f9218a9f7ee46dac4e8e7d3fa0f3bef5c0b7144b` on the M4 J773g with G16G B0, stock kernel `7.3.0-j773g-w4248`. Candidate Gallium SHA-256 `a569abf6b8bbfd79f990b6737db7b0647776611c64a6cf14638b233d8995dd28`. The candidate and direct-parent controls produced the same blue and yellow texels for LOD biases 2.0 and 3.0. The repeated cases used a uniform-selected two-element array and an SSBO-selected eight-element array at binding 2, including explicit `txb` bias 0.25.

All three GL 4.6 texture CTS cases passed with zero GPU faults. Host NIR tests cover the handle-lowering and maximum sampler-index controls. [Exact J773g hardware result](https://github.com/aurora-silicon/mesa/pull/1767#issuecomment-7446471917).
