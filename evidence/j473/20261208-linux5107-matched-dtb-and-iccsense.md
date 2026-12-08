# Linux #5107 J473 matched-DTB regression and ICCSense host tests

GX-ROWS booted the single-PR kernel from
`e8983019a480416d1f05ee87603d606da1764760` on J473 (M2, T8112)
with the matching DTB and a guarded one-shot. The Nouveau module was
built and present. The six-context GPU test, 16-dispatch compute test
and 12-second s2idle cycle passed with zero kernel faults. The operator
restored the saved kernel and verified zero failed units.

On the same machine, the native ARM64 GCC ICCSense host suite passed.
The run covered fixture behavior and kernel regression. Physical GP10x
eGPU telemetry remains outside this row.

[Exact-head J473 receipt](https://github.com/aurora-silicon/linux/pull/5107#issuecomment-7513092002)

[Single-PR kernel build](https://github.com/aurora-silicon/cloud-build/actions/runs/48018841095)
