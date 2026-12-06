# Linux #4713 Hyprland display regression on J413

J413 M2 MacBook Air, macOS 27.2 DCP firmware, 16K pages and default
kernel command line. The reporter names kernel `7.3.0-drm4713-ARCH+`
at Linux `3dfbf983627de61592c0863c3a220586c43cba97`.

- Hyprland held DRM master with the internal eDP panel active and both
  external DP connectors disabled. Atomic state had six planes, two
  CRTCs and one active CRTC.
- Three backlight setpoints read back correctly. One 15-second deep
  sleep passed with the same compositor, connector and atomic state.
- Zero failed systemd units and zero unexpected DRM/DCP/CRTC/atomic
  or page-flip warnings. The physical Type-C unplug/replug was outside
  this run.

[J413 test report](https://github.com/aurora-silicon/linux/pull/4713#issuecomment-7454242128)
