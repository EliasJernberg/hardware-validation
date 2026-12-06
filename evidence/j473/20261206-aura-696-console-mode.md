# Aura #696 HDMI boot console on J473

The author reports two guarded one-shots on a J473 M2 mini with an HDMI 1920×1080 sink, Stage 2 Aura `c54c1b665380f87c9b58d0922f5c7de9fb6d7b51` in candidate `eb424080`, retained DTB and U-Boot, and saved kernel `f5f6446c0265`. Both trials selected 1920×1080 at 60 Hz, displayed the logo, and handed the running DCP and 1920×1080 framebuffer to Linux. HDMI-A-1 was connected and Linux reported zero failed units. The saved Aura b19 baseline selected 1024×768.

This result covers the reported J473 sink and Stage 2 trials.

[Exact-head trial and restored baseline](https://github.com/aurora-silicon/aura/pull/696)
