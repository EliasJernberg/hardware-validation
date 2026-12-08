# Linux #5119 AV audio lifetime KUnit on J700

The contributor booted `3ce0d02f2d5c320162aaa3cdd6d90ba3beb63ab5` on a J700
MacBook Neo (T8140, G17P B1) with kernel `7.3.0-j700-avlife+`, SELinux
enforcing and KUnit enabled. All 20 `apple-av-audio-lifetime` tests passed
with zero skips and no workqueue warnings. The earlier fixture run had eight
`kernel/workqueue.c:4409` warnings while draining uninitialized work.

The internal display and KWin Wayland session were live and the wireless
interface was up. One s2idle and one deep-sleep cycle completed with two
successes, zero failures and no new warnings. The contributor reported the
suspend regression check on the same kernel.

[Contributor native run and configuration](https://github.com/aurora-silicon/linux/pull/5119)
