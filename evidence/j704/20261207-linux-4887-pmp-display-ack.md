# J704 external DCP PMP acknowledgments

The [Linux #4887 author](https://github.com/aurora-silicon/linux/pull/4887)
reports a J704 Stage 2 trial with a surgical DTB. The PR head at
readback was 7756d9f5016653f0f06dd01443e80d4d99e6a086.
Both external DCPs acknowledged their PMP requests at boot.
The monitor ran at 3840×2160 at 120 Hz with DSC across the three
tested USB-C ports. One port also used #4884. The test did not
include a live HDMI display or suspend with the 120 Hz mode active.
The report does not give a separate source SHA for the trial DTB.
