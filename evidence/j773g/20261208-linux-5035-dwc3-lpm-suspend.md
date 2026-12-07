# Linux #5035 DWC3 gadget LPM and suspend on J773g

The contributor tested exact PR head `e4d080e3a48932c48ed61edbc28cbcd719ce57df` on J773g (M4, T8132) using build `7.3.0-j773g-pr5035+` based on `712a9b810880`, with boot ID `3718738c-b042-47c6-b053-a6d965c45814`. The ATC selftest passed 15/15 cases and the DWC3 gadget selftest passed 11/11, rejecting all ten negative controls.

Before sleep, both device-mode controllers reported a clear USB 2.0 LPM capability bit and both host-mode controllers were active. Five-second s2idle and eight-second deep suspend both passed, with two PCIe links and the 4K display restored after deep resume. One controller remained in device mode with the LPM bit clear and another transitioned to host mode. The contributor reported zero DWC3 errors, kernel BUG/Oops/WARN messages, or failed units.

The run covers controller state and wake on J773g. The J413/J713 paired traffic trial is tracked separately.

[Contributor’s exact-head hardware result](https://github.com/aurora-silicon/linux/pull/5035#issuecomment-7489510452)
