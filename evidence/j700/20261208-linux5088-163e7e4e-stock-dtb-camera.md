# Linux #5088 stock-DTB display and camera regression on J700

The contributor ran a guarded one-shot on MacBook Neo J700 using Linux
`163e7e4ed47cffae9c2e819441fc370f71b35e95` and enabled KUnit. The
bare-metal H17P present suite passed, and the dropped-swap suite passed
31/31 cases. The ISP camera and V4L2 suites passed 34/34 and 16/16.

The internal display remained connected, and V4L2 returned 20/20 frames
before suspend and 5/5 after resume. The contributor discarded all
frames. A guarded s2idle and a guarded deep suspend both resumed
successfully. The stock kernel was restored with SELinux enforcing
and zero failed units.

The stock ESP device tree predates the camera indicator properties.
This run covers H17P test cases, scanout, capture, suspend and
stock-device-tree compatibility. A live test with the matching device
tree is still needed to measure indicator presentation before the
first camera buffer.

[Exact-head J700 hardware report](https://github.com/aurora-silicon/linux/pull/5088#issuecomment-7510931175)
