# aurora-silicon/linux#5132: built-in microphone standard, exact-head one-shot rows (a0aa04c6)

- **PR**: https://github.com/aurora-silicon/linux/pull/5132
- **Exact head**: `a0aa04c674618` (linux#5124 `5c77839b` merged into `17c0b41a`; no force push). `5c77839b` changes the DCP indicator admission (a capture is admitted while only another display is lit) and `aop_capture_gate.rs`; this PR's delta is unchanged.
- **Kernel**: `7.3.0-aurora-mic-5c77839b` from the linux#5124 `5c77839b` object tree; `snd-soc-aop.ko`, `snd-soc-t8152-aop-audio.ko`, `snd-soc-apple-mca.ko`, `snd-soc-macaudio.ko` and all Apple DTBs rebuilt from `a0aa04c6`. KUnit (aop_audio.kunitconfig, arm64 QEMU) 50/50.
- **Userspace (runtime only)**: speakerguardd `4e3062b7` (#367, merged), alsa-ucm-conf-asahi `f7ad8fb8` (#45, merged), asahi-audio `32827f35` (#62, merged); `aurora-diag mic-standard --gate` at aurora-diag `c292efbb` (#40, merged).
- **Method**: one-shot boot with the board's DTB from the same tree, trial guard and dead-man; saved default verified byte-identical before and after; night rules applied last.
- **Date**: 2026-12-09
- **Tainted**: no

| Mac | Head | Result | Detail |
| --- | --- | --- | --- |
| `J700` (MacBook Neo, T8140) | `a0aa04c6` | **PASS 15/15** | Card `AppleJ700Mic` "MacBook Neo Microphones", one source `sgv2.mic.j700` "MacBook Neo Microphone" (the default), no `lpai` node, no board code. Gate: captured with the panel on, EPERM with it off, captured again after the refusal. Evidence: `evidence/j700/20261209-linux5132-a0aa04c6-mic-standard.log` |
| `J413` (MacBook Air 13 M2, T8112) | `a0aa04c6` | **PASS 15/15** | Card `AppleJ413Mic` "MacBook Air Microphones", one source `sgv2.mic.j413` "MacBook Air Microphone" (the default), no `lpai` node, no board code. Gate: captured / EPERM / captured again. Evidence: `evidence/j413/20261209-linux5132-a0aa04c6-mic-standard.log` |

Earlier head `17c0b41a` (#5124 `17e850f7`): J700, J615, J713 (with linux#5156 + linux#5166) and J316s PASS (`pr-5132-17c0b41a-trb.md`).
Still to run: K114s (T6050) when a slot opens.
