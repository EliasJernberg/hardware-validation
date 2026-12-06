# J773g Mesa #1913 vertex ray-query validation

The contributor reports a J773g M4 G16G B0 with Mesa at
`1b87082b87a8afcb6cc2fdb949e2679a7b6f5765` and Linux main
`5b572f4c6a52`. The Vulkan ICD SHA-256 was
`44f780124baa05c4f796309077f72cb7b46a3756aa0c82307da1b742c3c7d368`.
The Aura version was unspecified.

| Coverage | Reported result |
| --- | --- |
| Vulkan ray-query built-ins | 516/516, including 43/43 vertex cases |
| Vulkan ray-query watertightness | 36/36, including 3/3 vertex cases |
| Mesh shader smoke | 61 pass, 6 unsupported, 0 failures |
| Kernel log | 0 new GPU faults or firmware recoveries |

The prior vertex results were 2/43 built-ins and 0/3 watertightness.
The contributor also reported ten passing native unit suites.
The separate J516s G15S run remains open.
[Contributor report](https://github.com/aurora-silicon/mesa/pull/1913)
