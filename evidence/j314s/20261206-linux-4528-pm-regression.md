# J314s M1 Pro boot and suspend regression report

Linux #4528 head `00b9f98b61a0642c0400177800b3d5546bc06f08` was applied to main `28a93df508` with the companion RTKit series and one local GPU naming change. The author reported two fresh boots, then three of three 30-second RTC s2idle cycles with no kernel WARNING or BUG. Speakersafetyd.service also failed on the control. The combined build had no active wakeup-hold caller.

[Author test report](https://github.com/aurora-silicon/linux/pull/4528)

The same build included the three commits ending at [Linux #4529 head c48f7481fe6e](https://github.com/aurora-silicon/linux/pull/4529). The author reported all 13 RTKit start-up lines on the two fresh boots and all three s2idle cycles waking on the RTC alarm. The eight new RTKit and mailbox exports had no caller. This receipt covers boot and s2idle regression on the combined image.
