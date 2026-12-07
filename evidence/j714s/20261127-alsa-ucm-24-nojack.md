# J714s HPAI microphone capture with the no-jack profile

On J714s with kernel `7.3.0-8b0a383`, the contributor reported zero mixer controls for `AppleJ714HPAI` and silence on all three raw channels with the lid closed. With the lid open, raw channel RMS was −61.9, −61.4 and −56.7 dBFS. Filtered RMS was −26.0 dBFS using the J714 microphone graph.

The contributor used the `3chan-nojack` profile from the alternate change. The result does not qualify alsa-ucm-conf-asahi PR #24 at `2ed6dc6ce10c078349e5f1018901e43a8b9ff899`, which selects `3chan` and references `Internal Mic Jack`.

[Contributor report](https://github.com/aurora-silicon/alsa-ucm-conf-asahi/pull/24#issuecomment-7210482982)
