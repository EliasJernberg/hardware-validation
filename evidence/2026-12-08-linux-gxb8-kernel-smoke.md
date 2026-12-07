# GX-ROWS batch8 boot, graphics, and suspend smoke

GX-ROWS booted `7.3.0-aurora-gxb8` on J615 (T8122), J700 (T8140), and J713 (T8132). The kit manifest identifies combined commit `acca320c48d0ded3970284f4b7bb43e42b771792` on base `fa738928df762ea0a9f44ba201ab1377efe4ffa5` and records the four PR revisions below. The results describe the combined kernel.

All three boards passed 60 graphics draws across six contexts, 16 compute dispatches with readback, and a 12-second s2idle wake. Each recorded zero kernel faults after the run. The J700 and J713 final-state logs show their saved kernels running and the trial marker cleared. J615 initially remained on the trial kernel. MAC-J615 completed its restore, and HAPTICS-PARITY independently verified saved `f5f6446c0265` running and no pending one-shot boot entry.

| PR | Revision carried by the batch | Target behavior outside this smoke test |
| --- | --- | --- |
| [#5042](https://github.com/aurora-silicon/linux/pull/5042) | `ace4ff7e6073f6d13f645f40b305aabc9877bbd9` | G18 firmware-path selection on a G18 board. |
| [#3273](https://github.com/aurora-silicon/linux/pull/3273) | `27a792d392b75ae6b04b915a4d4a8b90f5852f40` | Driving two external displays through a dock on T8132. |
| [#3385](https://github.com/aurora-silicon/linux/pull/3385) | `5a3851cd357a6ebad7bea397bd141c9574fa188f` | TAS5770L amplifier gain from the boot device tree. |
| [#4348](https://github.com/aurora-silicon/linux/pull/4348) | `53056a7fe5353319888c522579c9b7d6fa4f6d32` | Render-pool VA pressure and interrupted submission. |
