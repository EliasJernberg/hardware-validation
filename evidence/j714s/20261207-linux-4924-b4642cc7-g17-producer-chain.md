# J714s Linux #4924 G17 cross-queue producer chains

The [contributor's J714s report](https://github.com/aurora-silicon/linux/pull/4924) gives Linux `b4642cc79a315ceb5b7099b984eb148c8f647e83` on M5 Pro (T6050, G17S). GTA V B1 at 2560×1440 with the `m5-rc79` Mesa ICD reported 75.53 FPS, with five passes at 64.32, 69.26, 73.78, 91.62 and 78.68 FPS and 16 SLC planes. The run recorded zero GPU faults and zero clamps. The contributor ran this head independently of Linux #4917.
