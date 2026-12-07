# Linux #5028 Wake-on-WLAN from deep sleep on J713

The contributor tested the exact t8132-j713 DTB built from 84fe1eb8bd748c867c8f9587ec7f618f8b00e2c3 on the J713 MacBook Air M4. The kernel stayed on EDGE 84734bd09c79 with the default command line. With the previous DTB the network wake did not resume deep sleep, and the system woke on the fallback RTC alarm.

With the exact candidate DTB, boot and Vulkan smoke passed and the system resumed after the network wake in 0.65 seconds. The SMC report identified the WLAN wake. The Broadcom driver retained its firmware and Wi-Fi passed three pings after resume. A separate no-packet control showed no WLAN wake and resumed after a USB-C event; Wi-Fi also passed three pings. The contributor reports zero Oops, DART faults or failed services in the boot check.

This is the J713 DTB result. J715, J604 and J773g runtime results remain open.

[Contributor’s exact-head test report](https://github.com/aurora-silicon/linux/pull/5028)
