# Mesa #1922 scratch-to-MRT output on J413

- Revision: `acc8b0d7aef2965e61dbc5cc50fd2af67a4dc596`, Borealis Mesa 26.3.0-devel overlay.
- Target: J413, M2 MacBook Air, T8112, G14G B0, 16 KiB pages.
- Result: The reporter observed 265 Asahi unit tests passing, two skips and zero failures. A fragment shader used a dynamically indexed private array in divergent control flow before a reconverged two-attachment MRT output. All pixels in both 32-by-32 attachments matched in each of ten live Vulkan passes. The kernel log showed zero GPU faults or warnings.
- Scope: Native G14G overlay and the reported scratch-to-MRT case.
- Source: https://github.com/aurora-silicon/mesa/pull/1922#issuecomment-7462273228
