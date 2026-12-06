# Linux #4648 T8132 display DART on J773g

A contributor booted exact Linux `7af9e8c559492f5b76f6c2f393b703ac0da89bb9` on J773g as `7.3.0-j773g-4648-7af9e8c5+` (trial boot `726ef974-e39e-4039-8b23-64e929553721`). Both external display DARTs bound and exposed the named GAPF register. The external DP output remained connected and enabled across a 20-second deep sleep. All eight Vulkan stress cases passed, with valid compute and render results after resume. Final GPU counters covered 278,152 jobs with zero faults, recoveries or hang kills. The contributor returned to stock and cleaned up trial artifacts.

This run covers the affected T8132 J773g display path. T8142 wiring was outside this run.

[Exact hardware result](https://github.com/aurora-silicon/linux/pull/4648#issuecomment-7449644240)
