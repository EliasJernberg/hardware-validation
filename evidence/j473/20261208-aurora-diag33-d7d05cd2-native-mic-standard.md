# aurora-diag #33 revised microphone-standard checks on J473

GX-ROWS tested exact source `d7d05cd2289f32c5e202d1326e39ddb4675ecd40`
on J473 (M2, native ARM64) with Python 3.15.2 on the saved Linux kernel.
Python compilation, nine focused microphone-standard cases and all
226 tests in the full suite passed. The live desktop command returned
`"result": "n/a"` for the no-built-in-microphone case.

This row covers desktop behavior and the host fixtures. Live laptop
microphone discovery remains a separate test.

[Exact-head J473 test receipt](https://github.com/aurora-silicon/aurora-diag/pull/33#issuecomment-7514282225)
