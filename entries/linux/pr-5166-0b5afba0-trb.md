# aurora-silicon/linux#5166: T8132 low-power microphone DART stream, exact-head one-shot row (0b5afba0)

- **PR**: https://github.com/aurora-silicon/linux/pull/5166
- **Exact head**: `0b5afba009fc` = linux#5132 `8382da4c` (merged on main as `2da0fa65`) + this PR's two DTS files (`iommus = <&aop_dart 8>` on `aop_audio` for t8132-j713 and t8132-j715).
- **Kernel**: the #5132 `8382da4c` exact-head kit (release string `7.3.0-aurora-mic-5c77839b`; it carries linux#5156). t8132-j713.dtb and t8132-j715.dtb were rebuilt from `0b5afba0`, and the booted DTB has `iommus = <0x7f 0x08>` on the microphone node.
- **Userspace (runtime only)**: speakerguardd `4e3062b7`, alsa-ucm-conf-asahi `f7ad8fb8`, asahi-audio `32827f35`; `aurora-diag mic-standard --gate` at `c292efbb`.
- **Method**: one-shot boot with the matched DTB, trial guard and dead-man; saved default verified byte-identical before and after; night rules applied last.
- **Date**: 2026-12-09
- **Tainted**: no

| Mac | Head | Result | Detail |
| --- | --- | --- | --- |
| `J713` (MacBook Air 13 M4, T8132) | `0b5afba0` | **PASS 15/15** | Card `AppleJ713Mic` "MacBook Air Microphones", one source (the default), no `lpai` node. Gate: lpai captured with the panel on, EPERM with it off, captured again. `dart_faults=0`. Evidence: `evidence/j713/20261209-linux5166-0b5afba0-mic-standard.log` |

Earlier: `a70b984f` J713 PASS (`pr-5132-17c0b41a-trb.md`, with #5156); `9af249ae` DTB build row (board `629b3a5f`).
Not run: J715 (no lab Mac; same SoC node and stream).
