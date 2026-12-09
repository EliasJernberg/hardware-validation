# Mesa #2215 dense-texture compute rematerialization on J716c

The author ran a cache-disabled Borealis A/B on J716c (M5 Max, T6050) at Mesa `665a0f18212a1394ef8c08917b777b89e7ad0817`, with tested library SHA-256 prefix `bfd437997dc0`, kernel `7.3.0-daily11+` and dEQP-VK `7ba03cdac7ae`. The exact-head compiler tests recorded 2,377 passes, one skip and zero failures. Tainted evidence: no. [Exact-head evidence](https://github.com/aurora-silicon/mesa/pull/2215)

| Vulkan CTS group | Pass | Not supported | A/B differences |
| --- | --- | --- | --- |
| Compute | 377 | 123 | 0 |
| GLSL loops | 500 | 0 | 0 |
| GLSL texture functions | 197 | 11 | 0 |

The author reported zero failures, crashes, timeouts or new GPU faults at the exact head. The 63.04 versus 62.60 warm FPS result came from the earlier `e71c1bb268fd` build, whose target shader code generation matched according to the report.
