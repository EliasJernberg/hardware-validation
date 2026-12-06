# Mesa #1150 G17D capabilities on J775D

The contributor reports testing exact Mesa head `3cf40859f8de5195943ce562f1b97018142fe583` on J775D M5 Ultra. Vulkan exposed descriptor buffers, 3D sparse residency and 128 vertex output components. Descriptor-buffer CTS recorded 5,318 passes, 114 unsupported and zero failures on each die, including graphics_rgen 5/5 per die. The 3D sparse and 128-output coverage recorded zero failures. Zink passed Wayland and surfaceless EGL/GLES smoke in auto, descriptor-buffer and lazy modes, with zero new GPU errors or failed systemd units.

[Contributor test report](https://github.com/aurora-silicon/mesa/pull/1150)
