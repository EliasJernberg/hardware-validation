# Linux #4973 Pascal fan telemetry on J473

The contributor tested the Linux #4973 source at 4fbf5f0e4c694c4ae82faca34d8ea0e8ffe4a963 on an M2 Mac mini (J473) with a GTX 1080 in a Thunderbolt enclosure. The test module combined the exact thermal changes with the companion Nouveau updates #4769 and #4255 on kernel base b6c1f647.

Read-only fan duty and speed were visible while the card retained fan control. During a 20-second headless vkmark load the duty rose from 35% to 50% and fan speed from 416 to 1096 RPM. The contributor reported 8/8 checks passing and zero Nouveau fan, thermal, or tachometer faults, then restored the saved boot.

[Exact-source hardware report](https://github.com/aurora-silicon/linux/pull/4973#issuecomment-7482946224)
