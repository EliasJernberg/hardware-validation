# J704 trackpad touch states and palm classification

The [Linux #4854 author](https://github.com/aurora-silicon/linux/pull/4854)
reports a J704 running linux-aurora 7.3.0.aurora1-56 with the two
proposed properties applied to its installed DTB. The trackpad
advertised ABS_MT_TOOL_TYPE, typing with resting palms produced
MT_TOOL_PALM within 0–32 ms, and the cursor stayed still. Pointing,
two-finger scrolling and tap-to-click remained functional.

Replay of the captured reports classified 0/21 finger contacts as
palms and rejected 98.6% of palm reports, covering 19/20 palm
contacts. One short thumb contact with a hand-class report was
classified as palm. This was a property-equivalent DTB overlay.
