# J516s GPU telemetry report for Linux #4963

The [contributor's report](https://github.com/aurora-silicon/linux/pull/4963)
identifies kernel source `59ff3ba3c0225880b7634a382bb7aaa353249e50` on
J516s (M3 Pro, T6030), paired with a J516s DTB from main.

Under a GLES workload, utilization reached 99–100%, the reported GPU
frequency reached 1.38 GHz, and the busy-time counter advanced. DRM fdinfo
also reported 1.38 GHz for the vertex, fragment, and compute engines.
The operator recorded two successful s2idle cycles. Telemetry initially
reported stale data after wake, then recovered to 100% utilization and
1.38 GHz under load. Deep suspend was refused and remains outside this
result. The reported idle system-power increase was approximately 0.6 W.

This receipt records the reported measurements on that kernel and DTB
pair. The trial's DTB build hash and installed-kernel qualification
remain pending.
