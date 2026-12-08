# Aurora Diag #31 privacy demo on J700 and J413

The contributor tested exact revision `7b5084cc6230324a41fff5635aec76cdd9d1e753`
on the saved EDGE kernel `7.3.0-669c36d9`, without rebooting. On J700 (Neo),
the camera, main microphone and low-power microphone ran together in
headless mode and the command exited 0. The window closed and released both
audio capture PCMs. On J413 (M2 Air) at the login screen, no desktop user
owned the seat. The demo correctly reported missing device permission.

The contributor also reported 215 passing checks, including 36 new fixtures.
Earlier revisions ran all three sources on J616s and J615 and correctly
reported all three absent on J473. Those native reports predate this head.
The panel-off privacy-gate refusal was outside this run. The contributor
did not run audible loopback.

[Contributor hardware and fixture results](https://github.com/aurora-silicon/aurora-diag/pull/31)
