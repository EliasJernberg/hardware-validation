# Linux #4671 DT validation

The receipts pin each run to PR head `f7d1ce8c196ebf984e375f4a7dc9a0ed508940b2`. All four systems returned to stock after testing.

| Board | Coverage | Receipt |
| --- | --- | --- |
| J713 | Changed T8132 GPU-memory DTB. Wi-Fi, GPU rendering and s2idle passed. | [J713 report](https://github.com/aurora-silicon/linux/pull/4671#issuecomment-7451110078) |
| J700 | Second-family DTB boot control. Wi-Fi, rendering and s2idle passed. | [J700 report](https://github.com/aurora-silicon/linux/pull/4671#issuecomment-7451110078) |
| J616s | Changed T6040 path on a guarded DTB-only boot, including same-boot s2idle wake. | [J616s report](https://github.com/aurora-silicon/linux/pull/4671#issuecomment-7451065869) |
| J773g | Preservation with a parent-identical DTB. GPU stress passed 8/8 and RTC deep sleep resumed. | [J773g report](https://github.com/aurora-silicon/linux/pull/4671#issuecomment-7451179021) |
