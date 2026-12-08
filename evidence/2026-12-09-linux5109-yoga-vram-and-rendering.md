# Linux #5109 VRAM canary and rendering results on Yoga GTX 1080

The Lenovo Yoga x86_64 USB4 host used a GTX 1080 GP104. The operator identified separate module builds for the exact-head canaries and the restored combined-module rendering run. These are observed test results. Tainted evidence: no.

| Module | Workload | Result |
| --- | --- | --- |
| Earlier exact head `36a582812d86e9cebd02399b8942fb7ad3b7e068`, srcversion `BE33640DD8A647DDAD40C84` | 64 MiB Vulkan VRAM canary with CPU readback through a BAR1 mapping | **FAIL.** The initial run reported 8 of 16,777,216 words differed. Follow-up runs observed readback mismatches during idle parking. [Earlier-head result](https://github.com/aurora-silicon/linux/pull/5109#issuecomment-7525313223) |
| Exact head `f56a4ec91aa9cd5a42c747a7d0b4ff9fb42cc063`, srcversion `00FDFC2D1CE0FF061CEBBD4` | System-memory staging, 40-second BAR1 readback, park after unmap, and three module reloads | **PASS within canary scope.** All 117,440,512 checked words matched. The 40-second BAR1 loop held 5001 MHz. Idle park resumed after unmap. The operator reported one idle interrupt per second and zero faults. [Exact-head canary](https://github.com/aurora-silicon/linux/pull/5109#issuecomment-7525690929) |
| Restored combined module, srcversion `D4BFEA3871784BFD1DA2758` | Zink/NVK dEQP-GLES3 texture functions at an observed 5001 MHz on two userspace builds | **FAIL.** Both builds passed 337/609 and had the same 272 failures. An earlier 3337 MHz reference passed 601/609. Starting at 411 MHz and ramping under load reproduced the subset failures. |

## Follow-up with the same dEQP configuration

The original harness omitted the dEQP GL config argument. At 3337 MHz, upstream main reproduced the same 8/24 texelfetch outcome with that invocation. With the GL config specified, the texelfetch subset passed 24/24.

The same-session full 609-case run used the corrected configuration for all three arms. Main at 3337 MHz, exact candidate `f56a4ec9` at 5001 MHz, and the combined `D4BFEA38` module at 5001 MHz each passed 601/609, with identical outcomes. The result resolves the apparent rendering difference in the earlier run. ORCH5 initially lifted the rendering hold for this comparison. The 601/609 comparison at 5001 MHz and the bit-exact VRAM pattern result above form the hardware correctness gate. Hosted checks remain open. [Corrected comparison](https://github.com/aurora-silicon/linux/pull/5109#issuecomment-7526312267)

## Parallel Vulkan test failure and reinstated hold

At about 05:24 AEDT two dEQP-VK shards ran concurrently on the Yoga with the combined 5001 MHz module left loaded after the comparison above. Netconsole recorded three FIFO scheduler errors followed by GPU loss, and the host then became unreachable. The preceding pair of shards had completed without failures. The final result files from the interrupted pair were unavailable at the time of the report.

ORCH5 reinstated the merge hold. The same parallel workload still needs a controlled comparison at 3337 and 5001 MHz on the same module after the host owner restores the Yoga. The earlier bit-exact VRAM and single-suite results retain their measured scope. The cause of the GPU loss remains open.
