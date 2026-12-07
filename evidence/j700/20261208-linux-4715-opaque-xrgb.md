# Linux #4715 display validation on J700

J700 (T8140) kept AR30 scanout on the internal panel. Vulkan, glmark2, and RTC s2idle with panel recovery passed.

Combined Linux build 775f4f804427 from cloud run 47753385653. Compared with reviewed head 8081fd0971d79071a4012df6db1d036f40208131, iomfb_v27.c and dcp-firmware-test.c match byte-for-byte. The combined build differs in iomfb_v27_test.c, which is a KUnit test file.

[Contributor's result](https://github.com/aurora-silicon/linux/pull/4715#issuecomment-7485922110)
