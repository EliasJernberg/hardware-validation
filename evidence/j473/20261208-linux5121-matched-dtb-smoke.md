# Linux #5121 J473 matched-DTB regression

GX-ROWS booted the single-PR kernel from
`66fd5d7b990f6b849634255c6910d8e82250e2d8` on J473 (M2, T8112)
using a guarded one-shot with the matching DTB. The boot loaded
appledrm. The six-context GPU test, 16-dispatch compute test and
12-second s2idle passed with zero kernel faults. The operator restored
the saved kernel and verified zero failed units after return.

The cloud build did not enable KUnit autorun. This third-family row
covers runtime regression. The DPMS fixture coverage is recorded
separately on J516s and J700.

[Exact-head J473 runtime receipt](https://github.com/aurora-silicon/linux/pull/5121#issuecomment-7513332105)

[Single-PR kernel build](https://github.com/aurora-silicon/cloud-build/actions/runs/48010204513)

[Contributor's J516s DPMS KUnit report](../j516s/20261208-linux5121-66fd5d7b-dpms-kunit.md)
