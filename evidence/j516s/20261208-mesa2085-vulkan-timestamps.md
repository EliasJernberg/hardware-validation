# J516s Mesa #2085 Vulkan timestamp and draw regression

The contributor tested `75dbbfe99d4bd16f68bb0f9fe367925c1401c0c0` on J516s (M3 Pro, G15S B1). The native arm64 release build passed 1,679/1,679 stamp tests and 4,580/4,580 prior-stream tests. [Contributor results](https://github.com/aurora-silicon/mesa/pull/2085#issuecomment-7491812048)

With Mesa `26.3.0-devel` reporting `git-75dbbfe99d` on stock kernel `7.3.0-f3822`, live Vulkan passed 8/8 API smoke, 80/80 graphics timestamp, 35/35 miscellaneous timestamp and 4/4 triangle draw cases. The contributor reported zero GPU faults or recoveries. SELinux and systemd unit counts were unreported.
