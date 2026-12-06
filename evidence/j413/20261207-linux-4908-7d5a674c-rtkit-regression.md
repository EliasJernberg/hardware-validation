# J413 Linux #4908 RTKit regression

The [J413 report](https://github.com/aurora-silicon/linux/pull/4908#issuecomment-7464818057) identifies exact Linux head `7d5a674c346a817b93f7c3b342590807a6e4b790` on a MacBook Air M2 (T8112, G14G B0). The boot used the default kernel command line, 16 KiB pages and `user4k=on`. GPU, display, SMC, AOP, DockChannel, SEP, PMP, NVMe, ISP and ANE receive interrupts were active.

Before and after two 15-second RTC-woken deep-sleep cycles, Borealis verified 50 of 50 64 KiB buffer-copy submits and the ISP captured 30 of 30 1080p NV12 frames. Both resumes succeeded, Wi-Fi reconnected, and the report records zero failed units, kernel warnings or RTKit/mailbox faults. The row covers shared RTKit behavior on M2. The G17 hard-IRQ path requires a G17 result.
