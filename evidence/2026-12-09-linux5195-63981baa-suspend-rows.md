# Linux #5195 repeat suspend at 63981baa

The following native receipts exercised `63981baa55b5e7271da275de79edead9f8182174` on three machines.

| Mac | Deep sleep | Suspend-to-idle |
| --- | --- | --- |
| J516s (T6030) | 5/5 | 3/3 |
| J700 (T8140) | 6/6 | 1/1 |
| J773g (T8132) | 7/7 with external DP | 3/3 after DWC3 recovery |

On J773g, a separate immediate attempt 36 ms after deep resume was refused with EBUSY while DWC3 was still re-probing. The next suspend-to-idle passed once the controller recovered. The two-parent landing `4fe4d3074633eb1cbee348a3d3d4337179a57155` includes reviewed `103c3d3e3b00a464d36b6aebea0cdbcff3e07de8`, whose change relative to the tested commit adjusts comments in the ATC driver. The native results above belong to the exact tested build. [J516s](https://github.com/aurora-silicon/linux/pull/5195#issuecomment-7527993331) [J700](https://github.com/aurora-silicon/linux/pull/5195#issuecomment-7529019806) [J773g](https://github.com/aurora-silicon/linux/pull/5195#issuecomment-7529352620) [Landing](https://github.com/aurora-silicon/linux/commit/4fe4d3074633eb1cbee348a3d3d4337179a57155)
