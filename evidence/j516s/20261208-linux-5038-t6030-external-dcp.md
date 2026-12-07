# Linux #5038 J516s T6030 external DCP bring-up

The author reports testing exact Linux head `9a70fe83cb734371c50693f21e890ab09ff26317` on J516s (M3 Pro, T6030), with Aura Stage 2 `e7268283ba`, the updated J516s DTB and the macOS 27.2 stub. Both external DCPs enabled native display DART and Type-C routes. DRM bound all three DCPs and registered the internal panel, HDMI and six DP connectors.

In two consecutive late-refusal sleep tests (`apple_sleep.refuse_late=1`), both external DCPs stopped and reported acknowledgments from all 12 display gate clocks, and all three DCPs restarted warm. This exercises teardown and restart during late sleep abort. The report documents the internal panel connected and does not report an external display driving pixels. Live KUnit passed for firmware (14/14), S2R (9/9), S2R PMC (24/24), handoff (5/5), topology (8/8), CEC (13/13), and DRM (17/17).

[Exact-head contributor report](https://github.com/aurora-silicon/linux/pull/5038)

## Replacement head 4e2446dd

The contributor reports testing exact head `4e2446dd7d5035c9673b31a9efd70f097e078f34` on J516s, with Aura `b5c5a92163` and an updated J516s DTB. Both external DCPs and the internal DCP bound. Live ARM64 KUnit passed 91/91 checks, including the native component-unbind PM regression test.

During a late-refusal deep-sleep exercise both external DCPs stopped, all 12 display gate acknowledgments were observed, and all three DCPs restarted warm. The row covers target bind and late-abort teardown/restart.

[Exact replacement-head J516s result](https://github.com/aurora-silicon/linux/pull/5038#issuecomment-7489612740)
