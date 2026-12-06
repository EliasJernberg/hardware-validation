# Linux #4916 J804 CPU frequency and thermal telemetry

- Kernel revision reported by the tester: `eed3db5c47eb0402793ce801cda313fe73012b7c`.
- Target: J804. Both CPU frequency policies registered, with 20 operating points on the P/M policy and seven on the E policy. A pinned load reached the top state on each policy before and after s2idle.
- Both CPU cooling devices bound to the DT thermal zone. All 30 selected temperature channels were present, and hwmon exposed 169 channels. Idle parking reported zero failures on both policies. The five-second suspend/resume completed successfully with no errors in the reported kernel error log.
- Scope: tester-reported operation, thermal telemetry and state binding at boot, scaling and short suspend/resume. The passive threshold was not reached in the reported run.
- Source: https://github.com/aurora-silicon/linux/pull/4916
