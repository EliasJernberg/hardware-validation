# Linux #5138 GTX 1080 thermal soak on Yoga

PASCAL-BOOST ran two ten-minute Vulkan compute ALU workloads on a
Lenovo Yoga with a USB4 GTX 1080 (GP104), using the combined Nouveau
module. The earlier build carried the first gradual thermal controller.
The second build's GP100 clock source matched exact review head
`cbee0841b283f991b1385a08258d576c760f7e10`. The bench recorded the
expected loaded module source version before starting.

| Case | Mean core clock | Peak temperature | Mean compute throughput |
| --- | ---: | ---: | ---: |
| Earlier combined build | 1,560.9 MHz | 81 °C | 3,036.2 GFLOP/s |
| `cbee0841` clock source | 1,412.3 MHz | 83 °C | 2,671.7 GFLOP/s |

At `cbee0841`, the last five minutes averaged 1,360.0 MHz. The tester
reported 76 samples at 83 °C, 121 hard thermal guard step-downs and zero
gradual controller steps. Throughput fell by 12% relative to the
previous combined build on the same host. This is the measured
regression against the earlier implementation. A stock-module baseline
and a soak of replacement head `6be21289` are separate cases.

[Kernel PR and original soak context](https://github.com/aurora-silicon/linux/pull/5138)

[Independent review of the replacement](https://github.com/aurora-silicon/linux/pull/5138#pullrequestreview-6239518362)
