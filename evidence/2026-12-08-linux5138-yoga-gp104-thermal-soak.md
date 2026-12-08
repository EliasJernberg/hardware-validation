# Linux #5138 GTX 1080 thermal soak on Yoga

PASCAL-BOOST ran three ten-minute Vulkan compute ALU workloads on a
Lenovo Yoga with a USB4 GTX 1080 (GP104), using the combined Nouveau
module. The earlier build carried the first gradual thermal controller.
The second build's GP100 clock source matched exact review head
`cbee0841b283f991b1385a08258d576c760f7e10`. The bench recorded the
expected loaded module source version before starting.

| Case | Mean core clock | Peak temperature | Mean compute throughput |
| --- | ---: | ---: | ---: |
| Earlier combined build | 1,560.9 MHz | 81 °C | 3,036.2 GFLOP/s |
| `cbee0841` clock source | 1,412.3 MHz | 83 °C | 2,671.7 GFLOP/s |
| `6be21289` clock source, during active load | 1,561.0 MHz | 82 °C | 3,019.8 GFLOP/s |

At `cbee0841`, the last five minutes averaged 1,360.0 MHz. The tester
reported 76 samples at 83 °C, 121 hard thermal guard step-downs and zero
gradual controller steps. Throughput fell by 12% relative to the
previous combined build on the same host. This is the measured
regression against the earlier implementation.

The replacement `6be212897cfec4cf7e72b806a639dc378c0192c5` recovered the
steady-load throughput and held around 79 °C after the ramp. The gradual
cap settled at about 1,571 MHz. The tester reported no samples at 83 °C
and two guard step-downs during the initial ramp. The average clock
including idle gaps was 1,493.8 MHz. This covers the active-load thermal
case. The measured-power and pinned-clock findings remain on the source
review. A stock-module baseline on the same host remains pending.

[Kernel PR and original soak context](https://github.com/aurora-silicon/linux/pull/5138)

[Independent review of the replacement](https://github.com/aurora-silicon/linux/pull/5138#pullrequestreview-6239518362)
