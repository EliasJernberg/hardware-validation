# Linux #4622 render-gating boundary on J813

The contributor tested exact head `2bd630d1d4de9bb484c9bda6788e89aaf8bdb6f1` on J813 (MacBook Air M5, G17G) with a 2 ms GPU idle delay. The host fixture and `asahi_g17_*` boot KUnit suites passed. All 6,800 GLES2 FBO render pairs passed pixel readback, including periodic redraw, the 1.0–4.0 ms idle-boundary sweep, back-to-back bursts, and rendering after s2idle and deep suspend. Both suspend attempts succeeded, the deep resume counter advanced from zero to one, and the tester reported no timeouts, GPU faults or warnings.

The receipt is for the PR head. The current main integration's separately added advance-only paths still have an open review and native coverage request.

[Contributor report](https://github.com/aurora-silicon/linux/pull/4622#issuecomment-7447027578)
