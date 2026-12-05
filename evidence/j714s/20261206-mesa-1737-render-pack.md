# Mesa #1737 render-pack smoke on J714s

The author ran the exact Mesa build `ecebf9065932e9818421196e83fccf65d3b352e4` on J714s (M5 Pro, G17S B1). The reported Vulkan driver string was `Mesa 26.3.0-devel (git-ecebf90659)`. Linux reported `7.3.0-m5-pr67` and boot ID `96fb6ded-69b2-4612-bd32-7ce274d21875`. [Author hardware receipt](https://github.com/aurora-silicon/mesa/pull/1737#issuecomment-7443875469).

`gpubench-rt-vk --test rt.scene --depths 2 --runs 2 --run-ms 300` reported 455.8 FPS, CRC `3d294d0e` and zero kernel GPU faults. The workload combines graphics, compute, ray tracing and timestamp queries with headless WSI. The receipt covers that workload. The host tests cover the discarded-stream and matching heap-reset cases independently. [J714s workload](https://github.com/aurora-silicon/mesa/pull/1737#issuecomment-7443875469), [host results](https://github.com/aurora-silicon/mesa/pull/1737#issuecomment-7443675259).

The PR description separately reports an earlier J714s run on Mesa `c590e3cf82`, with `rt.scene` at 401.9 FPS and CRC `b541b83e`, and GTA V Enhanced at 77.09 FPS in Pass 4 on its stock kernel and 77.55 FPS with `rc49`. Those measurements use a different Mesa revision and workload configuration. [Earlier measurements](https://github.com/aurora-silicon/mesa/pull/1737).
