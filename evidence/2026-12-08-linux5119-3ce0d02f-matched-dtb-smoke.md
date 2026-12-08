# Linux #5119 matched-DTB kernel smoke on J473 and J616s

GX-ROWS booted the single-PR kernel built from
`3ce0d02f2d5c320162aaa3cdd6d90ba3beb63ab5` using cloud build
`48009594484` and matched DTBs in guarded one-shot trials.

J473 (T8112) and J616s (T6040) both loaded appledrm and passed 60
framebuffer checks across six GPU contexts, the 16-dispatch compute test and a
12-second s2idle cycle. Both reported zero kernel faults and zero
failed units. The operator restored the production kernel
`7.3.0-669c36d9743b-47910677095.1-aurora-edge` on both Macs.

These results cover boot and runtime regression. The AV-lifetime
KUnit suite did not autorun in these two trials.

[Exact-head matched-DTB receipt](https://github.com/aurora-silicon/linux/pull/5119#issuecomment-7511325300) · [Single-PR kernel build](https://github.com/aurora-silicon/cloud-build/actions/runs/48009594484)
