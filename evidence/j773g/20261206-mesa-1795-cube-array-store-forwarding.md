# Mesa #1795 cube-array image forwarding on J773g

J773g ran a Borealis Vulkan overlay at exact Mesa `efe4b6e10d11741155c308f9a8181e13e1c999fc` on stock kernel `7.3.0-j773g-w4248`. The image-store forwarding suite passed 23/23. A compute probe wrote and loaded all 12 cube-array faces and matched CPU reference CRC `bda96e09`. The focused Vulkan regression suite validated all cases. The runner reported zero recoveries or hangs, removed the overlay, and verified the stock driver.

[Exact hardware result](https://github.com/aurora-silicon/mesa/pull/1795#issuecomment-7448644121)
