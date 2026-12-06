# Mesa 509dea46 release overlay

- Revision: Mesa `509dea4648e0aabf0c8b352702541af43217a5d6`, tested as a Vulkan/GL overlay on shipped Linux `f5f6446c`.
- J316s (M1 Pro): Reported compute CTS pass and Geekbench 6 Vulkan score of 52.4k against 44.8k for shipped Mesa, alternating run order.
- The release notes also report overlay smoke passes on J413, J615, J713, J316s and an A18 Pro laptop, using glmark2, vkcube and Mesa smoke.
- Scope: Overlay observations. The reports leave package installation qualification and the dedicated M3, M4 and M5 Pro GPU rows outstanding.
- Sources: https://github.com/aurora-silicon/fedora-aurora/pull/663, https://github.com/aurora-silicon/debian-aurora/pull/62, https://github.com/aurora-silicon/alarm-aurora/pull/588
