# Aura #734 native firmware-checker verification

The host-tool checks ran on two aarch64 families at exact Aura head `e724c5f245447bcad52ccf4e90498dd4d58e2de8` with Python 3.15.2 and no reboot. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/aura/pull/734#issuecomment-7525892238)

| Mac | SoC | Python compile | Firmware checker | Firmware-test suite |
| --- | --- | --- | --- | --- |
| J473 | T8112 | Passed | Passed | 44/44 |
| J700 | T8140 | Passed | Passed | 44/44 |

This records the host-tool results for the tested head. The board row contains no firmware images or catalog contents.
