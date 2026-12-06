# J813 Linux #4466 camera noise reduction after teardown changes

The [contributor's J813 report](https://github.com/aurora-silicon/linux/pull/4466#issuecomment-7465281658) identifies exact Linux head `6c6c9d50609f20c94d9f53f307ae2bc74d9e32f5` and trial kernel `7.3.0-aurora-j813-pr4466+` on the M5 MacBook Air (T8142).

The active ANE endpoint selected the 3040 by 2880 sensor configuration. At 1080p the NV12 capture returned 60 frames at 30.01 fps with 174 ANE interrupts. At 720p it returned 60 frames at 30.00 fps with 150 ANE interrupts. The firmware stopped cleanly on idle, and a 240-frame 1080p stream survived an RTC-woken deep-sleep cycle with one recorded resume.

The J813 report records 68 ISP, 88 ANE program, 16 cold-firmware, four platform and ten PM recovery tests passed, with one cold-firmware skip. It records zero failed units or ISP/ANE/DART faults. The hardware result covers normal capture, idle and resume. The comment reports failed endpoint teardown in a separate host callback replay.
