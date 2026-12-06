# Mesa #1790 dynamic descriptor copies on J773g

The J773g M4 Mac mini ran the exact Mesa `643c91e0478e663590d38abfc7cd86396becffda` Vulkan overlay with the stock kernel `7.3.0-j773g-w4248`. Dynamic UBO/SSBO and static SSBO copies passed across all four dynamic offset cases. The focused Vulkan set validated convolution, bindless UBO, compute chain, and deferred rendering. The runner reported zero health errors or GPU recoveries, removed the overlay, and verified the stock driver.

[Hardware result](https://github.com/aurora-silicon/mesa/pull/1790#issuecomment-7448108607)
