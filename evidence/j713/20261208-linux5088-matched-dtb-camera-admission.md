# Linux #5088 J713 camera admission with matched DTB

NOTCH-PRIVACY booted J713 (M4 Air) at exact
`163e7e4ed47cffae9c2e819441fc370f71b35e95` with the matching J713 DTB
and Aura `dev-12e72d8212bb` in a guarded one-shot. The internal panel
ran at 2560×1664 in Fedora GNOME Wayland. The DTB supplied the matching
camera routing and lacked explicit panel cutout geometry.

Direct V4L2 capture completed 20/20 buffers. All frames were discarded.
DCP confirmed the camera indicator 16.718 ms after request. The first
buffer completed at 274.862 ms, 258.144 ms after presentation.

All three DCPs bound, three 300-frame GPU smoke runs passed, and the
trial recorded zero oopses or DART faults. The same Bluetooth recovery
message appeared on the saved boot. The operator removed the trial
payload and verified the saved kernel and Stage 2, empty next entry,
SELinux Enforcing and zero failed units.

[Exact-head J713 hardware receipt](https://github.com/aurora-silicon/linux/pull/5088#issuecomment-7513974467)

[Exact ARM64 kernel and DTB bundle](https://github.com/aurora-silicon/cloud-build/actions/runs/48013232680/artifacts/16156451044)

[Separate J700 stock-DTB regression](../j700/20261208-linux5088-163e7e4e-stock-dtb-camera.md)
