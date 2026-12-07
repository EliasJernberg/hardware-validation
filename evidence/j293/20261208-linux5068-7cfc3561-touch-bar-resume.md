# Linux #5068 J293 Touch Bar resume with Device Tree configuration

The contributor tested Linux `7cfc356112c77528c9be19bf32b73050ba80e78f` on J293 with OS and system firmware 27.2. The live Device Tree contained the D-PHY property. All three suspend-to-RAM cycles succeeded and resumed within the same boot. The display driver reported restored D-PHY state and selected command-mode scanout after power loss. [Contributor report](https://github.com/aurora-silicon/linux/pull/5068)

Restarting tiny-dfr restored the Touch Bar display in 266 ms. The contributor reported no flip completion or vblank timeouts, no failed units and no new kernel errors. J493 testing remains open.

This entry documents the same contributor run as the [other J293 receipt](20261208-linux-5068-7cfc3561-touch-bar-resume.md).
