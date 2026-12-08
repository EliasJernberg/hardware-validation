# Linux #4742 J473 matched-DTB non-regression

GX-ROWS booted the single-PR kernel from
`69311c13f742d53060e64bc7623a7d77b150cb7d` on J473 (M2, T8112)
using a guarded one-shot and matching J473 DTB. The boot loaded
appledrm and passed the six-context GPU smoke, 16-dispatch compute
test and 12-second s2idle cycle, with zero kernel faults and zero
failed units. The operator returned to the saved kernel
`7.3.0-669c36d9743b-47910677095.1-aurora-edge` and verified zero
failed units after return.

J473 uses an external display. The target T6041 internal ProMotion
VRR panel and relight remain to be tested.

[Exact-head J473 hardware receipt](https://github.com/aurora-silicon/linux/pull/4742#issuecomment-7512532653)

[Single-PR kernel build](https://github.com/aurora-silicon/cloud-build/actions/runs/48008497258)
