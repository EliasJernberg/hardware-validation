# J516s Mesa #1980 per-raygen kernel validation

The [maintainer's J516s report](https://github.com/aurora-silicon/mesa/pull/1980) identifies Mesa `b1d4f76c4b19e4dcf881d2337024b3cb360d7d6c` on the M3 Pro (T6030, G15S B1), running Linux `7.3.0-m3fix-m3p156`.

The reported group results were 30 of 30 trace-rays command cases, 262 of 262 supported shader-binding table cases, 301 of 301 pipeline-library cases and 105 of 105 supported miscellaneous cases. The trace-rays and shader-binding table checks also passed with verification mode enabled. Six targeted unit suites passed. The report records zero GPU faults and a return to the stock kernel.
