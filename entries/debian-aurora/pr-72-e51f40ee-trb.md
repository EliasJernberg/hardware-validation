# aurora-silicon/debian-aurora#72 (`e51f40eeecdca9b217476dd8eee8cd5502f71ea2`) — 2-Family Exact-Head Verification

- **PR**: `aurora-silicon/debian-aurora#72` (`libva-v4l2-request: drop legacy asahi_drv_video.so symlink`)
- **Tested head**: `e51f40eeecdca9b217476dd8eee8cd5502f71ea2` (archive sha256 `2152ce5dda401a446d9b77b79c08d627e3db4a1e31d4e951e29a841273c57c1c`)
- **Date**: 2026-12-08 (`2026-12-07T18:54Z`)
- **Result**: **PASS**
  - `J700` (MacBook Neo, `apple,j700`/`T8140`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): `recipe.json` valid, `debian/rules` & `debian/control` retain `aurora_drv_video.so` and omit legacy `asahi_drv_video.so`; live `renderD128` `DRIVER=aurora`, `avd` (`video19`) + `apple-ave` (`video17`) present, `SELinux=Enforcing`, `FAILED_UNITS=0`.
  - `J713` (MacBook Air 13" M4, `apple,j713`/`T8132`, kernel `7.3.0-84734bd09c79-47817180667.1-aurora-edge`): `recipe.json` valid, `debian/rules` & `debian/control` verified; live `renderD128` `DRIVER=aurora-g16`, `avd` (`video16`) + `apple-ave` (`video18`) present, `SELinux=Enforcing`, `FAILED_UNITS=0`.
