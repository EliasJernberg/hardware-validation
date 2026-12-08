# Linux #5114 DRM parser KUnit mutex on J700

The author reported a guarded one-shot boot on J700 (T8140) with `kunit.enable=1` and SELinux enforcing. The reported kernel `7.3.0-j700-kunitfix+` was a combined build based on `3c1d69075ca9` carrying the Linux #5114 patch at `153e7c773da25a66f9bc2a1d293d53b72b73c325`. Linux #5114's patch applies to that base without context fuzz. Boot ID `313d23fa-f702-4bb5-a847-7f483cd042ee`.

The boot log reported zero `drm_mode_probed_add` mutex warnings. The author recorded seven such warnings on an earlier kernel at `0fe524768b6e`. The built-in display and KWin Wayland remained active. One s2idle and one deep sleep passed, and the machine was restored to stock `7.3.0-41.fc44.aurora.aarch64` with zero failed units. This receipt covers the reported combined test boot.

[Native test report](https://github.com/aurora-silicon/linux/pull/5114)
