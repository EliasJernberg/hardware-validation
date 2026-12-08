# Linux #5128 native firmware facts tooling verification

GX-ROWS tested exact source `9e4b8927305f85374b52c83421e920f077a82759`
on J473 (M2, native ARM64), booted on kernel
`7.3.0-669c36d9743b-47910677095.1-aurora-edge`. Python compilation,
CLI help, and the facts-update merge and refusal cases passed for ANE,
AVE, GPU, and DCP. GPU generator checks passed 16/16, AVE checks passed
11/11, and the DCP check passed with 59 driver tags across 237 entries.
The run exercised userspace tooling on the saved kernel.

[Exact-head native test receipt](https://github.com/aurora-silicon/linux/pull/5128#issuecomment-7512053258)
