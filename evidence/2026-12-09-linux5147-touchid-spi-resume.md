# Linux #5147 Touch ID controller resume

The owner ran one-shot boots with matched DTBs and the default command
line on a `407ecca4` kernel. The signed `spi-apple.ko` was rebuilt after
applying `91c8a040907048fd40a3ba5f9d08f8b4f1a12cd0`. The head delta changes
the SPI driver and its test. Each row includes boot and a 10-second
s2idle cycle followed by RTC wake.

| Board | SoC | SPI sensor mode | Boot | After wake |
| --- | --- | --- | --- | --- |
| J700 | T8140 | 2 | SEP ready, zero gated events | SEP ready, zero gated events |
| J616s | T6040 | 2 | SEP ready, zero gated events | SEP ready, zero gated events |
| K114s | T6050 | 2 | SEP ready, zero gated events | SEP ready, zero gated events |
| J413 | T8112 | 1 | SEP ready, zero gated events | SEP ready, zero gated events |

All four reported zero failed units and one successful sleep transition.
K114s had the known baseline DCP errors. The J413 kit used the standard
DTB on firmware 27 and lost MTP keyboard and trackpad. The Touch ID result
covers only the rebuilt SPI module. The same receipt reports 17/17 arm64
QEMU KUnit passes.

[Four-board receipt](https://github.com/aurora-silicon/linux/pull/5147#issuecomment-7520320735)
