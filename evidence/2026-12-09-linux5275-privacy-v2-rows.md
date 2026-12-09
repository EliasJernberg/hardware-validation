# Linux #5275 capture privacy v2 on J700 and J713

The contributor tested a fleet-config kernel of the draft
https://github.com/aurora-silicon/linux/pull/5275 head `0709017d` (release
`7.3.0-aurora-privv2-0709017d`, strict mode by default) on one-shot trial
boots of J700 (Neo) and J713 (M4 Air). Both Macs returned to their saved
default afterwards, byte-identical.

On both Macs, under GNOME and under sway, the kernel admitted the camera, the
main microphone and the low-power microphone only after the display reported
a present carrying the indicator. The display trace shows the request and then
the present for each source mask (camera 0x1, main 0x2, low-power 0x4, mixed
0x3). Switching the style between outline, dot and auto while the camera
streamed kept every frame and left the uncovered counter at 0. Turning the
panel off with a stream running revoked it: the queue failed with EIO, and a
new stream opened while dark was refused. After the panel came back, capture
worked again. Raising the mode from 1 to 2 locked it: lowering failed and the
style stayed switchable.

The first J713 run, on the previous head `d4334c18`, found a real bug: the
display never registered as the indicator's provider, so every capture was
refused. The fix is in this head.

Not covered yet: eyes on the panel (the indicator layer cannot be read back
from userspace, so a human must confirm the dot); J615, K114s and J413 rows.
Under sway the first "power on" sent 3 s after "power off" fails in wlroots
while the display firmware is still powering down; a retry lights the panel.
No camera frames or microphone samples were kept.

[Draft pull request](https://github.com/aurora-silicon/linux/pull/5275)
