# J604 HDMI route enumeration

The contributor [reports a boot pass](https://github.com/aurora-silicon/linux/pull/4186#issuecomment-7456906231)
on J604 (T8132) with firmware 26.6.2, default command line, and
`7.3.0-j604hdmi-b96c563a+` from
[Linux #4186](https://github.com/aurora-silicon/linux/pull/4186) at
`b96c563a84a3719d75656f50e43ee76c96ccf880`.

The internal panel and both external display controllers adopted
successfully. The native HDMI connector appeared as HDMI-A-1 with
HPD low and no attached sink. The contributor reported zero DART
faults and zero new kernel warnings or errors, with SELinux enforcing.

This row covers boot and connector enumeration. HDMI sink detection,
active display output, replug, and s2idle with HDMI remain open.
