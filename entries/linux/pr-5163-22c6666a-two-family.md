# Linux #5163 native Apple scaler suspend and resume

- PR https://github.com/aurora-silicon/linux/pull/5163
- Head `22c6666a6e9f0820df2707b4b94741297ec425e1`. Tested across T8140 and T6030. Tainted evidence: no.

| Mac | Build and test | Result |
| --- | --- | --- |
| J700, MacBook Neo, T8140 | File-disjoint integration into main `23ff117bff67`, with byte-identical scaler driver blob. Native probe followed by an eight-second guarded suspend-to-RAM. | Scaler probed and bound. One successful suspend, zero scaler or DART faults. |
| J516s, MacBook Pro M3 Pro, T6030 | Exact head and matching DTB. Three NM12-to-BA24 frames each at 640×480 and 1920×1080, before and after an eight-second s2idle. | Both sizes matched bit-for-bit, runtime suspend was restored, and there were zero scaler or DART faults. Focused host tests passed 10/10. |

The two rows cover the tested probe, sleep and pixel-buffer paths.

[J700 receipt](https://github.com/aurora-silicon/linux/pull/5163#issuecomment-7519491347) · [J516s receipt](https://github.com/aurora-silicon/linux/pull/5163#issuecomment-7522513304)
