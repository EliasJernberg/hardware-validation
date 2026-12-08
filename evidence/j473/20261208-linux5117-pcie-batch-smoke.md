# Linux #5117 J473 PCIe batch non-regression

GX-ROWS booted a file-disjoint batch containing
`4c47da1243268cea3e387140239529013100a187` and Linux #4742, #5121
and #5107 on top of `feebf517706c`. The guarded J473 one-shot
used a matching DTB. With the Apple PCIe driver built in, the
six-context GPU test, 16-dispatch compute test and 12-second s2idle
cycle passed with zero kernel faults. The operator restored the saved
kernel and verified zero failed units.

This row covers J473 non-regression on the composite build. Physical
tunneled PCIe-C attach at this source revision remains open.

[Exact-source composite boot receipt](https://github.com/aurora-silicon/linux/pull/5117#issuecomment-7513459314)
