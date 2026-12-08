# Linux #5107 J713 matched-DTB kernel regression

GX-ROWS ran exact `e8983019a480416d1f05ee87603d606da1764760` on
J713 (M4, T8132) using the reported single-PR cloud build and the
matched `t8132-j713.dtb`, SHA-256 prefix `d2ba4707e0bb6161`.

The trial verified the native ARM64 Nouveau module was present.
Sixty six-context GPU iterations, the compute smoke and a 12-second
s2idle wake through the Apple PMU RTC passed. The report records zero
post-wake kernel faults and one pre-existing transient AOP unit failure
at trial boot. The saved edge kernel and Stage 2 were restored, with no
failed units and the trial boot entry removed.

The J713 test covers kernel/module regression. The separate J473 test
also exercised the native GP10x sensor host test suite. Physical GTX
1080 sensor qualification is outside both reports.

[J713 exact-head result](https://github.com/aurora-silicon/linux/pull/5107#issuecomment-7515654953)

[J473 native test and kernel regression](https://github.com/aurora-silicon/linux/pull/5107#issuecomment-7513092002)
