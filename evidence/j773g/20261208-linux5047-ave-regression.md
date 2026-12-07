# Linux #5047 J773g AVE regression checks

The contributor reports testing replacement Linux head `aadad71eb916696a75f7c2a68df89462574711e0` on J773g (T8132) in kernel `7.3.0-j773g-pr5047+`, built from main `712a9b810880` plus the exact PR. AVE and DART bound and the AVE power-management host test passed.

H.264 and HEVC each encoded and decoded 60 packets at 720p30 before sleep, then 60 packets at 1080p30 after RTC1 s2idle and deep sleep. Both sleep cycles succeeded. DisplayPort returned at 3840×2160. The report records zero AVE/DART faults, kernel warnings or oopses, and failed systemd services.

This row covers an existing T8132 encoder. The J873g/T8152 target report on the earlier head is recorded separately.

[Exact replacement-head contributor result](https://github.com/aurora-silicon/linux/pull/5047#issuecomment-7490388066)
