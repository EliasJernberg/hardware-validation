# Linux #5125 J473 Touch ID sensor check

GX-ROWS tested exact tooling source
`8eb6e2b25728978ed60934ecaa07327ab0eb15ae` on J473 (M2, native ARM64)
with Python 3.15.2 and the saved Linux kernel. Shell syntax and Python
compilation passed, and all 16 sensor-present tests passed.

The live read-only command returned status 1 on the desktop with no
internal sensor, as expected. The laptop reader-startup wait was
covered by fixtures in this run.

[Exact-head J473 test receipt](https://github.com/aurora-silicon/linux/pull/5125#issuecomment-7514296680)
