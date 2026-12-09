# Aurora Steam Native #43 readback heap comparison on J616c

The author reported a same-boot J616c A/B at PR head `dc6f5d4d2f16288e76e3b5656d341eabdf821c98`. The comparison used Black Myth: Wukong Benchmark Tool at 1728×1117 with cinematic quality, frame generation and ray tracing disabled, and the same Borealis build with host-side async query copy. The opt-in patch landed as signed-off squash `519f80d8129b37863336d6e79663951b8abea8b5` with both modified blobs matching the reviewed head. Tainted evidence: no. [Author's test report](https://github.com/aurora-silicon/aurora-steam-native/pull/43)

| Build | Runs | Arithmetic FPS | Harmonic FPS | 1% low FPS | CPU p99 |
| --- | --- | --- | --- | --- | --- |
| v7 control | 1 | 28.00 | 25.95 | 9.90 | 32.03 ms |
| v8 opt-in patch | 2 | 28.88 | 27.81 | 19.41 | 28.51 ms |

The author reported clean output and zero GPU faults in the three runs. This result covers one title on J616c under the reported stack and settings.
