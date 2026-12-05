# J316s camera media-device grouping

The Linux #4545 tester booted a J316s MacBook Pro (T6000) with combined
kernel `7.3.0-k4543b+`, a matched Stage 2 DTB, and the default command
line. The tested ISP source blob was reported identical to PR head
`7bb6aef2240e989a3844a383065a06f43a873f38`.

The V4L2 listing grouped the video and media nodes. The media-device
ioctl reported the Apple ISP driver and model and the platform bus ID.
A 10-second PMU RTC s2idle cycle passed. The report does not name an Aura
version or combined kernel commit.

Source [J316s test report](https://github.com/aurora-silicon/linux/pull/4545#issuecomment-7440308280).
