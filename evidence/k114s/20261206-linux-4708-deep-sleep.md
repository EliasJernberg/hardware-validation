# Linux #4708 K114s sleep DT test

The exact DT change `79cba0198c6d` was applied to EDGE `758681358af7` and tested through a guarded one-shot boot with Aura `dev-413fbc9d`. The sleep controller offered deep and selected it by default. The original DTB offered s2idle only.

With two external displays attached, all three timed suspend attempts were refused by external DCP quiesce. The Mac stayed in the same boot and restored the saved default. Deep sleep entry and wake are outstanding.

[Hardware receipt](https://github.com/aurora-silicon/linux/pull/4708#issuecomment-7453427275) · [DCP follow-up](https://github.com/aurora-silicon/linux/pull/4728)
