# Linux #4827 AVE audit logging on J413

On J413 (M2, T8112), the contributor compared exact head `e85a341bc2d9f1c1e35d776ad677d77b4206f114` with base `b8f918b97fd5` on the default kernel command line. A baseline H.264 encode emitted four routine AVE DART audit lines. The PR emitted zero at the default log level across three H.264 and three HEVC encodes, with all outputs verified by ffprobe.

Enabling dynamic debug restored four audit lines for one H.264 encode. Disabling it returned the next encode to zero lines. Two 15-second deep sleep cycles succeeded, and H.264 and HEVC encodes passed after resume. The contributor reported zero AVE errors, kernel warnings or failed systemd units. The unsafe-stream refusal path was outside the live test.

[Exact-head hardware report](https://github.com/aurora-silicon/linux/pull/4827#issuecomment-7458264481)
