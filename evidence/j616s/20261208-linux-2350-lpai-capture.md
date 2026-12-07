# Linux #2350 silent low-power audio capture on J616s

The contributor tested exact Linux head 660c0bffae3c068cbed5c86c6a9f1878b30575ff (7.3.0-x2350) on J616s, an M4 Pro T6040 MacBook Pro. Saved EDGE f5f6446c failed all three native and all three plug capture trials with a 20 ms request. At the PR head ALSA selected a 3,200-frame period and 6,400-frame buffer. All six trials passed without overruns. Native capture produced 1,920,000 bytes in each trial and plug capture produced 1,920,044 bytes in each trial.

The default-buffer control and both high-quality mic trials passed. One deliberate reader stall caused one overrun and recovered to a full native recording. Playback was off throughout. The reporter verified saved EDGE was restored, Enforcing, with zero failed units.

[Contributor's exact-head A/B result](https://github.com/aurora-silicon/linux/pull/2350#issuecomment-7486442833)
