# J713 saved-kernel XR24 baseline

Fleet Cadence queried the Apple DRM plane formats with `modetest -M apple -p` on J713's saved `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. All three primary planes (35, 52 and 65) advertised XR24. The three overlay planes (41, 58 and 71) did not advertise it. The receipt reports `gdm=active` and `shell=2` on the saved kernel. [Kernel release](https://github.com/aurora-silicon/linux/releases/tag/aurora-nightly-20261206.2).

This saved-kernel control predates the #4507 format change. The exact #4600 trial will test both GNOME and Hyprland separately. [Linux #4600](https://github.com/aurora-silicon/linux/pull/4600).
