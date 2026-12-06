# libva v4l2 request 7 J413 live video and fixture failures

The [J413 report](https://github.com/aurora-silicon/libva-v4l2_request/pull/7#issuecomment-7460433127)
identifies libva-v4l2_request #7 head d50df4af2c625393251166cc99ecee72a157e47e.
Five live decode streams each matched all 30 reference frames, including
H.264 High 10 and HEVC Main 10. Each of three live H.264/HEVC encode
streams produced 30 frames. No AVD, AVE, DART or vb2 errors were reported.
Native Meson passed 250/255 tests. Five failure-cleanup cases aborted
when encoder discovery hit the fixture's open wrapper on a real device.
Those five passed when rerun with encoder discovery disabled.
