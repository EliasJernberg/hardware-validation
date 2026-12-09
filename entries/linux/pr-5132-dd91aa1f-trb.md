# aurora-silicon/linux#5132: built-in microphone standard, exact-head one-shot rows (dd91aa1f)

- **PR**: https://github.com/aurora-silicon/linux/pull/5132
- **Exact head**: `dd91aa1fe362` = `44a9e6a0` with linux#5124 `ad663ead` merged in (clean merge, no force push). `44a9e6a0` = `ee520838` (the review fixes) + #5124 `39ad8005`; that merge gave both microphone PCMs #5124's indicator-ownership owner argument and kept #5132's ids, names and components.
- **Kernel**: release string `7.3.0-aurora-mic-5c77839b` (CONFIG_LOCALVERSION left alone so the build stays incremental). Full incremental build of Image, modules and all Apple DTBs from the exact `dd91aa1f` tree (#5124's display-gate change is built in). KUnit (aop_audio.kunitconfig, arm64 QEMU) 51/51. Host tests: aop-audio-open 11/11, aop-capture-activity, mic-indicator-dt and t6050-pmu-rtc-dt pass.
- **Userspace (runtime only)**: speakerguardd `4e3062b7` (#367, merged), alsa-ucm-conf-asahi `f7ad8fb8` (#45, merged), asahi-audio `32827f35` (#62, merged); `aurora-diag mic-standard --gate` at aurora-diag `c292efbb` (#40, merged).
- **Method**: one-shot boot with the board's DTB from the same tree, trial guard and dead-man; saved default verified byte-identical before and after; night rules applied last.
- **Date**: 2026-12-09
- **Tainted**: no

| Mac | Head | Result | Detail |
| --- | --- | --- | --- |
| `J700` (MacBook Neo, T8140) | `dd91aa1f` | **PASS 15/15** | Card `AppleJ700Mic` "MacBook Neo Microphones", one source `sgv2.mic.j700` "MacBook Neo Microphone" (the default), no `lpai` node, no board code. Gate: captured with the panel on, EPERM with it off, captured again after the refusal. Evidence: `evidence/j700/20261209-linux5132-dd91aa1f-mic-standard.log` |
| `J413` (MacBook Air 13 M2, T8112) | `dd91aa1f` | **PASS 15/15** | Card `AppleJ413Mic` "MacBook Air Microphones", one source `sgv2.mic.j413` "MacBook Air Microphone" (the default), no `lpai` node, no board code. Gate: captured / EPERM / captured again. Evidence: `evidence/j413/20261209-linux5132-dd91aa1f-mic-standard.log` |

Earlier heads: `44a9e6a0` J700 + J413 PASS (`pr-5132-44a9e6a0-trb.md`); `ee520838` J700 + J413 PASS (`pr-5132-ee520838-trb.md`); `a0aa04c6` J700 + J413 PASS (`pr-5132-a0aa04c6-trb.md`); `17c0b41a` (#5124 `17e850f7`): J700, J615, J713 (with linux#5156 + linux#5166) and J316s PASS (`pr-5132-17c0b41a-trb.md`).
Still to run: K114s (T6050) when a slot opens.
