# Linux #5070 J613 clamshell display routing

The contributor tested Linux `39b5a58da2f3f86249e83aff86a01191096763c9` on J613 (T8122) with OS firmware 14.7 and Hyprland. A 1080p display was connected to the left-front port and a 3440×1440 display to the left-back port. [Contributor results](https://github.com/aurora-silicon/linux/pull/5070)

On four lid closes, the former panel pipe lit the left-front display in 2.0–2.1 seconds. Three lid opens restored the panel in under 0.1 seconds while the other display retained its picture. Hotplug with the lid shut produced a picture after 2.5 seconds. A closed-lid boot lit the front display at 8.2 seconds, and both outputs recovered after display power off/on.

Two s2idle cycles woke by opening the lid and recovered the panel and the display on the external controller. Closing the lid again brought back the second display in 2.3 seconds. Closed-lid wake stayed untested. Deep sleep was refused at the tested base.
