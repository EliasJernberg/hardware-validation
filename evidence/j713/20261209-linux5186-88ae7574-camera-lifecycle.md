# Linux #5186 J713 camera lifecycle

NOTCH-PRIVACY booted exact Linux `88ae757448f96b3e07602dd7aac8bb9a4c9ed369` on J713 using [artifact 16211869211](https://github.com/aurora-silicon/cloud-build/actions/runs/48111601527/artifacts/16211869211), the matching J713 DTB, and a guarded one-shot Stage 2. Both the archive and staging hashes were independently verified.

The normal camera lifecycle checker passed 10 of 11 assertions. Fresh panel-off STREAMON returned ENODEV with no frames, DCP presentation or VB2 warning. Panel-on capture delivered all 20 frames and a DCP presentation. Held capture resumed with valid frames after relight and s2idle. Both held and idle s2idle advanced the suspend-success counter, and fresh capture after idle suspend delivered 20 frames with the indicator.

The first displayed relight swap was 2089 at 305.652629 seconds. The trace confirms the new indicator generation immediately after displayed swap 2090 at 305.669317 seconds, 16.688 ms after the first displayed swap. The later DRM snapshot shows the indicator plane attached. This capture fails the first-frame confirmation criterion and leaves the camera hold active. The checker returns 1 and its output reproduced byte-for-byte on independent replay. Physical lid operation was outside the test. [PR and test scope](https://github.com/aurora-silicon/linux/pull/5186)

## Completion-path diagnostics and saved return

The targeted diagnostic shows displayed swap 2176 completing through the brightness-only path. Swap 2177 is the first traced completion through the scanout path and immediately confirms indicator generation 14. The trace establishes transaction order and leaves the visible state during the brightness-only interval unmeasured. A separate relight repeat likewise confirmed generation 10 immediately after 2148, following displayed swap 2147. The original all-displayed-swap check remains failed.

The trial listed `aurora-sep-ready.service` as failed. After the normal trial, J713 returned on boot `cf35f8c8` with saved Stage 2 `ca9f46e1`, the trial marker cleared and the guard off. This is the normal-trial return. The owner retains any remaining lifecycle checks. [PR and hardware scope](https://github.com/aurora-silicon/linux/pull/5186)

## Diagnostic control and final saved return

A separate boot-scoped diagnostic control on the same exact artifact passed all three assertions. With the panel off, capture delivered 20 of 20 frames, DCP registered no presentation, and the kernel recorded that diagnostic mode was active. The normal first-displayed-swap result above still governs the camera-policy hold.

J713 returned from the diagnostic on saved boot `5068da09` at 07:57:38 AEDT. The saved Stage 2 was `ca9f46e1`, the trial marker was clear, and the guard was off. [PR and native scope](https://github.com/aurora-silicon/linux/pull/5186)

The owner verified the saved kernel `669c36d9`, boot-success flag set, empty next entry, SELinux enforcing, zero failed units, panel off and keyboard backlight at zero. The trial files were removed and both J713 aliases were released at 08:00:51 AEDT.
