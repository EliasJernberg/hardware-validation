# Aurora Diag #36 native privacy demo tests on J713

GX-ROWS ran the exact `7f228249c51c9120a57be806dbdbaa8edc4377fc` source
on the 13-inch M4 MacBook Air (J713, T8132), using native `aarch64` and
Python 3.15.2. The source tarball matched SHA-256
`86ce43b5b8bbeab3676cc73eb7045ee9349725cafafb2a84fcc9fc961f16a06f`.

`py_compile` passed. The focused privacy demo suite ran 41 tests with
one skip and zero failures. Full discovery ran 231 tests with seven
skips and zero failures. This read-only run covers the unit and threading
fixtures on J713. The J616s receipt covers live GTK click-through.

[J713 native test receipt](https://github.com/aurora-silicon/aurora-diag/pull/36#issuecomment-7514794409)

[J616s live GTK receipt](https://github.com/aurora-silicon/aurora-diag/pull/36#issuecomment-7514710118)

The later review confirmed that a failed background lookup can leave
live capture controls unable to retry. The native fixtures above
passed, and the live retry failure is tracked separately.

[Live retry failure](https://github.com/aurora-silicon/aurora-diag/issues/37)
