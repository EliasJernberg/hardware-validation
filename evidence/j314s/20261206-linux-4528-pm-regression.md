# J314s M1 Pro boot and suspend regression report

Linux #4528 head `00b9f98b61a0642c0400177800b3d5546bc06f08` was applied to main `28a93df508` with the companion RTKit series and one local GPU naming change. The author reported two fresh boots, then three of three 30-second RTC s2idle cycles with no kernel WARNING or BUG. Speakersafetyd.service also failed on the control. The combined build had no active wakeup-hold caller.

[Author test report](https://github.com/aurora-silicon/linux/pull/4528)
