# aurora-silicon/linux#5137: T6050 low-power microphone, exact-head regression rows (cc5ba84b)

- **PR**: https://github.com/aurora-silicon/linux/pull/5137
- **Exact head**: `cc5ba84ba52d` = `fefa7525`'s series on current main: #5137 + linux#5246 (merged) + the lpai-policy DT commit. Microphone, indicator and AOP sources are byte-identical to `fefa7525`, and the K114s DTB is byte-identical (K114s row: `pr-5137-fefa7525-trb.md`).
- **Kernel**: full incremental build of `cc5ba84b` (release string `7.3.0-aurora-mic-5c77839b`), no test modules. KUnit (aop_audio.kunitconfig + T8152=y) 51/51.
- **Userspace (runtime only)**: speakerguardd `4e3062b7`, alsa-ucm-conf-asahi `f7ad8fb8`, asahi-audio `32827f35`; `aurora-diag mic-standard --gate` at `c292efbb`.
- **Method**: one-shot boot with the matched DTB, trial guard and dead-man; saved default verified byte-identical before and after.
- **Date**: 2026-12-09
- **Tainted**: no

| Mac | Head | Result | Detail |
| --- | --- | --- | --- |
| `J700` (MacBook Neo, T8140) | `cc5ba84b` | **PASS 15/15** | Card `AppleJ700Mic`; gate: lpai captured with the panel on, EPERM with it off, captured again. Evidence: `evidence/j700/20261209-linux5137-cc5ba84b-mic-standard.log` |
| `J616s` (MacBook Pro 16 M4 Max, T6041) | `cc5ba84b` | **PASS 15/15** (gate step: see detail) | Card `AppleJ616Mic`; lpai captures through the T6041 ring (the shared geometry read #5137 refactors). The panel-off step captured instead of EPERM: since linux#5246 the J616s is an LED Mac whose microphone indicators are left to the desktop (its DTB has no `apple,hpai/lpai-indicator`). That is main's intended policy, and #5137 does not touch the J616s. aurora-diag's gate step still expects the old refusal. Evidence: `evidence/j616s/20261209-linux5137-cc5ba84b-mic-standard.log` |
