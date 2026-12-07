# APFS #88 firmware upgrade route on J700

UPGRADE-FLOW reports that `create --ahead-of-system-firmware` produced a personalized 27.2 (26B123) stub on a J700 MacBook Neo running 26.6.2. Creation and read-back succeeded.

Selecting the stub in Startup Options stalled at the Apple logo twice. The first attempt had no Data volume and the second had an encrypted Data volume. Neither attempt reached the update prompt. The system firmware stayed at 26.6.2.

[Creation result](https://github.com/aurora-silicon/apfs/pull/88) · [Startup Options result](https://github.com/aurora-silicon/apfs/pull/90)
