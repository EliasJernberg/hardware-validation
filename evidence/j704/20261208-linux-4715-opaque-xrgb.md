# Linux #4715 display validation on J704

J704 (T8142, firmware 27.2) advertised XR24 and XB24 on the internal primary plane. Stock Hyprland reported XRGB8888, with normal greeter and desktop colours. DPMS and deep resume passed, with the opaque format property accepted after both.

Combined Linux build 775f4f804427 from cloud run 47753385653. Compared with reviewed head 8081fd0971d79071a4012df6db1d036f40208131, iomfb_v27.c and dcp-firmware-test.c match byte-for-byte. The combined build differs in iomfb_v27_test.c, which is a KUnit test file.

[Contributor's result](https://github.com/aurora-silicon/linux/pull/4715#issuecomment-7486906184)
