# Linux #4631 K116s camera and face detection bring-up

The contributor tested K116s (T6050, firmware 27.2) on a combined Linux build that included the #4631 changes, its #4466 prerequisite, and additional K116s patches. Capture ran at 1080p30 (29.99 fps). The contributor reported face metadata in 293 of 300 frames, and setting the face detection control while streaming returned `EBUSY` without changing the value. The test boot reported zero failed units and zero new kernel errors.

This receipt covers the contributor's combined build. Exact-head installed boot, suspend while streaming, backlit exposure comparison and sibling validation remain open. [Contributor test report](https://github.com/aurora-silicon/linux/pull/4631).
