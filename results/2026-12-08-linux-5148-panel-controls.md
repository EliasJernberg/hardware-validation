# Linux #5148 native display controls

The DT-only patch at `55b136a9792b38867b9cba049df4a57136ec9017` was applied to the sealed camera kernel `163e7e4ed47cffae9c2e819441fc370f71b35e95`. The K114s and J700 DTBs rebuilt byte-identical to their sealed inputs. On J615 the panel geometry was the sole DTB delta.

| Mac | Scanout | Result |
| --- | --- | --- |
| J615 | 2880×1864 shown, 2880×1800 cropped | 20/20 valid buffers in each mode. DCP present preceded first completion by 174.848 ms shown and 176.666 ms cropped. |
| K114s | 3024×1986 PROLED | 20/20 valid buffers. DCP present preceded first completion by 471.778 ms. The AR24 plane measured 132×78 at (1446, 9). |
| J700 | 2408×1506, camera above the active area | 20/20 valid buffers. DCP present preceded first completion by 193.367 ms. The AR24 plane measured 320×32 at (1044, 0). |

K114s and J700 showed the reserved plane attached during capture and detached after stop. The harness discarded all captured buffers. Ramoops registered on K114s. Saved kernel and Stage 2, Enforcing, successful boot, empty next boot entry, zero failed units and trial cleanup were verified on all three machines.

[J615 result](https://github.com/aurora-silicon/linux/pull/5148#issuecomment-7519972066) · [K114s and J700 result](https://github.com/aurora-silicon/linux/pull/5148#issuecomment-7520878429)
