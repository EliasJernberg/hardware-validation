# Linux #5099 modular display KUnit on J700

The author reported clean modular build and modpost for Linux `0fe524768b6e9b6726ad707ba4b6a8832e3fb579` on J700 (T8140). The image used `CONFIG_DRM_APPLE=m`, `CONFIG_DRM_APPLE_DISPLAY_KUNIT_TEST=y`, `CONFIG_DRM_APPLE_KUNIT_TEST=m` and `CONFIG_KUNIT=m`. `appledrm.ko` imported `EXPORTED_FOR_KUNIT_TESTING`.

A guarded one-shot boot with KUnit enabled passed all 15 display firmware cases, nine external announce cases, and 26 announce cases. The tested OF node fixture emitted zero kobject warnings, and the running-hotplug teardown cases emitted zero workqueue warnings. The report noted unrelated parser mutex warnings. A separate guarded boot on the same image passed one s2idle and one deep sleep with the built-in screen active. The machine returned to the stock kernel with SELinux enforcing and zero failed units.

[Author’s exact-head J700 report](https://github.com/aurora-silicon/linux/pull/5099#issuecomment-7506583653) · [Combined batch56 test report](https://github.com/aurora-silicon/linux/pull/5099#issuecomment-7507757589)
