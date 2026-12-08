# Linux #5124 J713 microphone admission and resume baseline

MIC-HQ-AIRS used a guarded one-shot boot on the 13-inch M4 MacBook Air
(J713, T8132). The kernel was `f7516e660abd68baaf576d7bad6f107b53bc2495`
with a prototype DTB that added the panel cutout. The saved boot was
preserved and verified after the trial.

The main array admission test passed. The indicator was presented
2.869 ms after the request and the first userspace read completed at
18.724 ms, 15.855 ms after presentation. With the panel off, the direct
ALSA open failed before a present or read. The kernel reported `-19`
from the indicator check. The test kept no recordings.

With the camera and main array active, the DCP present carried mask
`0x3`. The live plane measured 324×65 at x=1118, y=0, and the renderer
replay matched that geometry around the housing. This applies to the
prototype DTB. The integrated PR head requires a separate trial.

In a separate suspend-to-idle comparison, the first array read after
stream preparation and restart timed out with `-EIO` in four of seven
trial cycles and five of seven cycles on the saved kernel
`669c36d9743bdea172f4a5cab076cad9252cee72`. Closing and reopening the
stream restored capture. This failure also affects the saved baseline.

[J713 prototype trial](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7514715977)

[Resume failure comparison](https://github.com/aurora-silicon/linux/issues/5141)
