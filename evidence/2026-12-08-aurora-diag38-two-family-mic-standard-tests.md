# Aurora Diag #38 microphone standard tests on J473 and J713

GX-ROWS tested exact `3965b2eaaee49c697a4ac90887aa8e5c98f39b29` with
native `aarch64` Python 3.15.2 on Fedora 45. The source archive SHA-256
prefix was `90ee2bc694fa`.

| Machine | Python compilation | Focused microphone tests | Full test discovery |
| --- | --- | --- | --- |
| J473 (T8112, M2) | PASS | 10 tests, zero failures | 232 tests, two skips, zero failures |
| J713 (T8132, M4) | PASS | 10 tests, zero failures | 232 tests, seven skips, zero failures |

This covers the test fixtures for input selection, PipeWire metadata
shape, and low-power capture outcomes. The separate J700 recording
covers live panel-on capture and panel-off refusal.

[Exact-head J473 and J713 results](https://github.com/aurora-silicon/aurora-diag/pull/38#issuecomment-7515526352)
