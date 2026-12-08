# Linux #5186 J713 camera lifecycle

NOTCH-PRIVACY booted exact Linux `88ae757448f96b3e07602dd7aac8bb9a4c9ed369` on J713 using [artifact 16211869211](https://github.com/aurora-silicon/cloud-build/actions/runs/48111601527/artifacts/16211869211), the matching J713 DTB, and a guarded one-shot Stage 2. Both the archive and staging hashes were independently verified.

The normal camera lifecycle checker passed 10 of 11 assertions. Fresh panel-off STREAMON returned ENODEV with no frames, DCP presentation or VB2 warning. Panel-on capture delivered all 20 frames and a DCP presentation. Held capture resumed with valid frames after relight and s2idle. Both held and idle s2idle advanced the suspend-success counter, and fresh capture after idle suspend delivered 20 frames with the indicator.

The first displayed relight swap was 2089 at 305.652629 seconds. The trace confirms the new indicator generation immediately after displayed swap 2090 at 305.669317 seconds, 16.688 ms after the first displayed swap. The later DRM snapshot shows the indicator plane attached. This capture fails the first-frame confirmation criterion and leaves the camera hold active. The checker returns 1 and its output reproduced byte-for-byte on independent replay. Physical lid operation was outside the test. [PR and test scope](https://github.com/aurora-silicon/linux/pull/5186)
