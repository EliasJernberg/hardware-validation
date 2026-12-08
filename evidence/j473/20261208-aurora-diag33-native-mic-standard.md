# aurora-diag #33 native microphone-standard verification

GX-ROWS tested exact source `1abc72919aefa8b88f9e582bac42a5135105c627`
on J473 (M2, native ARM64). Python compilation and all five focused
microphone-standard tests passed. The full suite ran 222 cases with
two skips and zero failures.

The live desktop CLI returned `"result": "n/a"` because the machine
has no AOP microphone array. Live laptop microphone enumeration
remains open.

[Exact-head native test receipt](https://github.com/aurora-silicon/aurora-diag/pull/33#issuecomment-7512295875)
