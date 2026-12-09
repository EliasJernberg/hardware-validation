# aurora-silicon/linux#5137: T6050 low-power microphone, K114s one-shot row (fefa7525)

- **PR**: https://github.com/aurora-silicon/linux/pull/5137
- **Tested tree**: `fefa7525f8ee` = #5137 `500ca885` + linux#5246 `03016e48` (merged in) + the lpai-policy DT change: J714c/s and J716c/s drop `apple,lpai-indicator`, and mic-indicator-dt-tests require the indicator on every audio node that describes the low-power ring. This is the series #5137 will carry once #5246 merges.
- **Kernel**: full incremental build of that tree (release string `7.3.0-aurora-mic-5c77839b`). aop.ko is a test build that logs the endpoint map at info level, used for this row only.
- **Userspace (runtime only)**: speakerguardd `4e3062b7`, alsa-ucm-conf-asahi `f7ad8fb8`, asahi-audio `32827f35`; `aurora-diag mic-standard --gate` at `c292efbb`.
- **Method**: one-shot boot with the matched DTB (both microphone indicators on `dcp`), trial guard and dead-man; saved default verified byte-identical before and after.
- **Date**: 2026-12-09
- **Tainted**: no

| Mac | Tree | Result | Detail |
| --- | --- | --- | --- |
| `K114s` (MacBook Pro 14 M5, T6050) | `fefa7525` | **PASS 15/15** | Card `AppleK114Mic` "MacBook Pro Microphones", PCM 0 `hpai`, PCM 1 `lpai`, one source (the default), no `lpai` node. Gate: lpai captured with the panel on, EPERM with it off, captured again. No AOP or DART kernel errors. Evidence: `evidence/k114s/20261209-linux5137-fefa7525-mic-standard.log` |

This is also the first T6050 row for the card standard from linux#5132.
