# Fedora #684 K114s camera indicator scanout

NOTCH-PRIVACY loaded the changed GNOME Shell resource from exact head `33b1ff09f0057f1778f49814c10c78a0e401ca96` on K114s, using Fedora 44 GNOME Shell `50.6-1.fc44.aurora6`, saved kernel `f5f6446c0265`, and Aura `1.0.0b19`.

With only the camera stream active, the corrected fullscreen scanout at 3024 × 1986 showed a complete green capsule over the test window. Pixel classification counted 2,145 green pixels and zero red or orange pixels. No camera frames or microphone audio were stored.

The reporter removed the resource overlay and temporary login settings and verified the saved boot, empty GRUB next entry, SELinux enforcing, zero failed units and reblanked display. The run covers the changed resource on real hardware. Installed RPM coverage and physical aperture alignment remain pending.

[Exact-resource K114s result](https://github.com/aurora-silicon/fedora-aurora/pull/684#issuecomment-7488745109)
