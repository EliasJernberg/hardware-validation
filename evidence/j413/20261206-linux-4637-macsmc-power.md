# Linux #4637 SMC power lifecycle on J413

A J413 M2 Air booted exact `abece5d100b1c663aad9b4bd468a224480b0dc72`, reached its Wayland desktop and reported consistent AC and battery telemetry. Five logging enable/disable cycles and concurrent logging toggles during five device unbind/bind cycles passed. Concurrent charge threshold readers and writes completed without errors. Deep sleep resumed with valid telemetry, then two more unbind/bind cycles passed. No power-supply, SMC or locking warnings were reported.

[Exact J413 result](https://github.com/aurora-silicon/linux/pull/4637#issuecomment-7449532989)
