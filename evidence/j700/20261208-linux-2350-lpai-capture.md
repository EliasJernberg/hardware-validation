# Linux #2350 silent low-power audio capture on J700

The contributor tested exact Linux head 660c0bffae3c068cbed5c86c6a9f1878b30575ff (7.3.0-x2350) on J700, a MacBook Neo with T8140. All three native and all three plug capture trials using a 20 ms request completed without overruns. Native capture produced 1,280,000 bytes per trial and plug capture produced 1,920,044 bytes per trial. The native path reported a 3,200-frame period and 6,400-frame buffer.

The default-buffer control and both high-quality mic trials passed. One deliberate reader stall caused one overrun and recovered to a full capture. Playback was off throughout. The reporter verified saved EDGE f5f6446c was restored, Enforcing, with zero failed units.

[Contributor's exact-head J700 result](https://github.com/aurora-silicon/linux/pull/2350#issuecomment-7470805123)
