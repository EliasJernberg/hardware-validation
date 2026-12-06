# Linux #4667 WLAN wake wiring on J773g

The exact `d7bdd21a9f692ac7ed87edd3e86da05cced73132` kernel and DTB booted on bare-metal J773g. The live WLAN node exposed wakeup-source. GPU stress passed 8/8 with zero faults, and RTC deep sleep woke on the same boot. The stock kernel was restored. The lab image lacked the required Wi-Fi firmware for active wake-on-WLAN packet validation.

[Exact-head J773g receipt](https://github.com/aurora-silicon/linux/pull/4667#issuecomment-7451031142)
