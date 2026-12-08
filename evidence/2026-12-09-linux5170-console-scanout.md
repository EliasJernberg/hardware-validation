# Linux #5170 console scanout: J700 regression and J713 production change

The exact Linux #5170 files from `3484d4ec3b62b799d903862cbeddd0ddda21835f` were tested on J700 (T8140, H17P, DCP firmware 26.6.2) in a file-disjoint build alongside #5179. The display host selftest passed, fbdev registered, and the internal eDP panel stayed connected and enabled across one deep suspend and resume. The contributor recorded zero kernel errors. [J700 exact-file receipt](https://github.com/aurora-silicon/linux/pull/5170#issuecomment-7523711081)

A separate J713 M4 configuration with firmware 26.6.2 restored visible LUKS and Sway-to-VT console output with the same production driver change. The original Hyprland-to-VT confirmation on the affected J713 configuration remains open. [J713 production change](https://github.com/aurora-silicon/linux/issues/3914#issuecomment-7488573930) · [Remaining confirmation](https://github.com/aurora-silicon/linux/issues/3914#issuecomment-7528966992)

The hosted DCP KUnit job reported 870 passes, three skips and zero failures. The signed Linux merge `8f95d8859b884eeafa845ebdcc7a4c1613386ed6` has the reviewed head as its second parent. [Hosted DCP tests](https://github.com/aurora-silicon/linux/actions/runs/48105212952/job/147698642701) · [Landing](https://github.com/aurora-silicon/linux/commit/8f95d8859b884eeafa845ebdcc7a4c1613386ed6)
