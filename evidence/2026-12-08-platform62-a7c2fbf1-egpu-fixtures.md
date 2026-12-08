# Aurora Platform #62 native eGPU script tests on J473 and J616s

GX-ROWS tested `a7c2fbf1f9c0c75d080a952c6a369b77f78bc8a3` on
native ARM64 Fedora 45, with Linux
`7.3.0-669c36d9743b-47910677095.1-aurora-edge` on both Macs.
The three eGPU scripts passed shell syntax validation, Python
compilation passed, and the temporary `DESTDIR` install was checked.
The NVIDIA eGPU fixture suite passed all eight tests on J473 (T8112)
in 0.482 seconds and all eight on J616s (T6040) in 0.368 seconds.

The runs covered the runtime and session scripts and the environment
generator. Neither machine had a physical NVIDIA eGPU attached.

[Exact-head native fixture receipt](https://github.com/aurora-silicon/aurora-platform/pull/62#issuecomment-7511401326)
