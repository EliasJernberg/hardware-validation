# J713 Linux #4851 internal panel scaling

The contributor reports a boot on J713 (M4 MacBook Air, T8132, firmware 27.2, internal 2560×1664 panel) with candidate `7.3.0-j713-20261206+` based on `9d46508f02b6` and including Linux #4851 commit `82f71e0924f4ead78012cebfed175a7f1158489f` unchanged.

- Sway 1.12 scanned out at native resolution and five reported scaled modes with zero DCP/DRM errors. The trace recorded 58 swap submits and 59 completions.
- GNOME/Mutter 51.2 scanned out at native resolution and 2944×1912 with 16 submits and 16 completions, zero DCP/DRM errors, and a clean VT switch back to Sway.
- All ten CPUs were online, no systemd units failed, and speaker protection remained active.

The result covers the internal panel on the combined candidate. External outputs and independent coverage of the clipping boundaries were outside this hardware result. [Contributor test report](https://github.com/aurora-silicon/linux/pull/4851)
