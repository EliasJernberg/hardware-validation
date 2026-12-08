# Linux #5148 native camera cutout and panel controls

Exact Linux `b433a6ff279cec652b82d861ddae609fa185975b` was tested with matched device trees. Tainted evidence: no.

| Mac | Exact-head trial result | Saved return |
| --- | --- | --- |
| J413 (T8112) | Live device tree had the expected 13-inch LCD cutout tuple. The internal panel stayed connected and enabled with zero oops or warnings. | Verified boot `4b1d8e49`, SELinux enforcing, zero failed units |
| J700 (T8140) | The notchless control had no panel-cutout property. The internal panel stayed connected and enabled with zero oops or warnings. | Verified boot `1164f742`, SELinux enforcing, zero failed units |
| J516s (T6030) | The live 16-inch cutout tuple and indicator surface matched. The internal display ran at 3456×2234 at 120 Hz. Camera capture delivered 20/20 frames, scanout CRC changed through capture and stop, and the operator reported zero DCP or ISP errors. | The cited receipt covers the trial. |

The J413 and J700 guarded one-shots used cloud build `48089464200`. The J516s receipt documents a separate RAM-chainloaded exact-head boot. [J413 and J700 one-shots](https://github.com/aurora-silicon/linux/pull/5148#issuecomment-7526251064) · [J516s capture](https://github.com/aurora-silicon/linux/pull/5148#issuecomment-7522677547)
