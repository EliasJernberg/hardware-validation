# J416c M2 Max boot and suspend regression report

Linux #4528 head `00b9f98b61a0642c0400177800b3d5546bc06f08` was applied to main `28a93df508` with the companion RTKit series and one local GPU naming change. The author reported a successful boot with no new kernel errors. This row covered boot only. The combined build had no active wakeup-hold caller.

[Author test report](https://github.com/aurora-silicon/linux/pull/4528)

The same build included the three commits ending at [Linux #4529 head c48f7481fe6e](https://github.com/aurora-silicon/linux/pull/4529). The author reported 13 of 13 RTKit co-processors up, with no new kernel errors against the comparison boot. The eight new RTKit and mailbox exports had no caller. This receipt covers boot regression on the combined image.
