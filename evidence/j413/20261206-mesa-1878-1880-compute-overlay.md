# Mesa #1878 and #1880 overlay smoke on J413 M2 Air (G14G B0)

The contributor reports running matching-source Mesa overlay
`0aad1e150be8` on saved Linux `f5f6446c0265` without a reboot.
Affected files match Mesa `d0f2ae670d43` and `60d8dff4b879`.

- Direct and indirect compute plus a zero-workgroup indirect
  launch produced 64 of 64 exact results.
- A GLES framebuffer passed readback with zero new kernel
  errors or GPU faults, SELinux enforcing and zero failed units.
- The report covers the compute and GLES paths on this board. Ray-tracing capture/replay execution is outside these tests.

[Compute and extension report](https://github.com/aurora-silicon/mesa/pull/1880#issuecomment-7454854115) ·
[Overlay build](https://github.com/aurora-silicon/cloud-build/actions/runs/47629889176)
