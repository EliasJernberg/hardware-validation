# Linux #4659 initial NFC binding trial on J473

The draft reports a J473 test on released kernel `078b889f` with live Aura b19. The stock DTB left the NFC driver unbound. Using the DTB from draft `f85a227b03d4738f096e086bf472d0a15a04301e` matched the driver and reached probe, where the released driver's follower ID check rejected the device. This is DTB-only evidence. A full-head kernel result remains pending.

[Contributor partial result](https://github.com/aurora-silicon/linux/pull/4659)
