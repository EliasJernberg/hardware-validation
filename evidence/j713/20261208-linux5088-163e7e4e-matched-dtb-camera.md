# Linux #5088 J713 native camera timing

J713 MacBook Air M4 passed the camera admission row on exact head `163e7e4ed47cffae9c2e819441fc370f71b35e95` with its matched `t8132-j713.dtb`. The guarded one-shot ran on internal eDP at 2560×1664 with Aura `dev-12e72d8212bb` and a Fedora GNOME Wayland session. This DTB did not advertise explicit cutout geometry.

- Direct V4L2 capture delivered **20/20 buffers**, with all frames discarded.
- DCP confirmed generation 1, camera mask `0x1`, **16.718 ms** after request. The first buffer completed at **274.862 ms** and dequeued at **274.876 ms**. The confirmed presentation preceded the first completed buffer by **258.144 ms**.
- All three DCPs bound. Three 300-frame Vulkan smoke runs passed on the Apple M4 GPU. The boot log recorded zero oopses and DART faults, and a Bluetooth controller-recovery message that also appeared on the saved boot.

The capture trace SHA-256 was `b44dfc76b2a592e15d0e8fb470b3c6eb3ebc4933875dd2cc58a99b6bcfe50a11`. [Exact AArch64 build and DTBs](https://github.com/aurora-silicon/cloud-build/actions/runs/48013232680/artifacts/16156451044)

The saved EDGE kernel `669c36d9743b` and the original Stage 2 hash `ca9f46e1afad87034abe65462c0c6908965486dad12399b9e1f61f3c2f99f722` matched before and after the trial. The trial payload was removed. Saved boot success was 1, GRUB next entry was empty, SELinux was Enforcing, and there were zero failed units.

[PR test receipt](https://github.com/aurora-silicon/linux/pull/5088#issuecomment-7513974467)
