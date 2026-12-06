# Linux #4669 QSPI probe on J773g

The exact `19b04fc77c4d7de27cf49be9950121b54599337b` kernel booted on J773g. The QSPI driver bound, probed SPI NOR, and exposed the NVRAM MTD partition with zero QSPI/MTD errors. The read-only smoke leaves write and erase policy outside its scope. GPU stress passed 8/8, RTC deep sleep woke on the same boot, and the machine returned to stock.

[Exact J773g report](https://github.com/aurora-silicon/linux/pull/4669#issuecomment-7451115278)
