# Linux #5130 matched-DTB regression test on J713

GX-ROWS ran exact `d95651d13de10cd1e773dccfa627072f41064f4d` on a
J713 M4 MacBook Air (T8132), using a guarded one-shot boot of the
single-PR cloud build and matched `t8132-j713.dtb`. The DTB SHA-256
prefix is `904e114d49d1ec24`.

The Apple display driver loaded. Sixty six-context GPU iterations and
the native compute smoke passed. A 12-second s2idle cycle woke through
the Apple PMU RTC. The tester recorded zero post-wake kernel faults and
zero failed units. The saved edge boot and Stage 2 were restored, and
the temporary boot entry was cleared.

This is a boot, GPU and sleep regression test. The physical HDMI audio
instance replacement case requires a connected external audio sink.
The separate J616s receipt covers another host regression test.

[J713 exact-head result](https://github.com/aurora-silicon/linux/pull/5130#issuecomment-7514942795)

[J616s exact-head result](https://github.com/aurora-silicon/linux/pull/5130#issuecomment-7514898789)
