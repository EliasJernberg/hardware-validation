# Linux #5021 DCP deep sleep on J313

The contributor tested a452cdf609ad5abba9befff1210ded566aa903b6 on a J313 M1 MacBook Air with 13.5 OS firmware and 27.2 system firmware. The internal display recovered after a devices-only suspend rehearsal. Both DCPs restarted.

Two RTC-woken deep sleeps also passed with apple-sep keystore_only=1. The internal panel and Hyprland rendering recovered after both wakes, with no DCP, DART, RTKit, GPU or SEP errors reported. No external display was attached.

[Contributor test report](https://github.com/aurora-silicon/linux/pull/5021)
