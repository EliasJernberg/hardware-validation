# Linux #4675 display and DT smoke

All runs pin `0c3199de436bdd87d1ef7bd727d0d88624ba6fe9` and returned to stock.

| Board | Coverage | Receipt |
| --- | --- | --- |
| J713 | Affected T8132 display-power, DART and Mesa DTB. Guarded DTB-only Wi-Fi, rendering and s2idle passed. | [J713 report](https://github.com/aurora-silicon/linux/pull/4675#issuecomment-7451515278) |
| J616s | Second-family DTB-only control. Wi-Fi, rendering and s2idle passed. | [J616s report](https://github.com/aurora-silicon/linux/pull/4675#issuecomment-7451515278) |
| J773g | Exact kernel and DTB. Live display-power wiring and Mesa SPI property verified. GPU stress passed 8/8 and deep sleep resumed with no new faults. | [J773g report](https://github.com/aurora-silicon/linux/pull/4675#issuecomment-7451527286) |

T8152 DART and T602x wake wiring remain outside the scope of these rows.
