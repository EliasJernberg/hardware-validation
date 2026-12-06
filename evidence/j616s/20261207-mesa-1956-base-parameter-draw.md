# J616s Mesa #1956 base-parameter draw and rollover

The [contributor](https://github.com/aurora-silicon/mesa/pull/1956#issuecomment-7462372648) tested Mesa head `cbf3892ac632790f75c2ac09c924a4410554ed8c` on J616s M4 Pro (G16S B1, arm64, 4 KiB user pages). The native CPU upload benchmark passed its base-instance correctness cases, including inline and relocated parameters, negative indexed offsets, indirect fallback and rollback on failure.

The Asahi suite reported 268 passes, two skips and zero failures. Three live Vulkan pixel-readback cases passed, covering direct and indexed offsets, push constants, indirect fallback, fragment root reads and a 2,500-draw rollover.

The contributor measured base-instance draw preparation at 20.6 ns minimum and 22.9 ns median, compared with a reported 76.8 ns minimum baseline in the pinned-CPU benchmark.
