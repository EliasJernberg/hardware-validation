# Linux #5124 microphone refusal on J316s (M1 Pro 16)

Guarded one-shot at exact head `8b282eb9953b04f3b9d1c069c7bacc76ae511c40`
(kernel built from the identical 0862a037 tree, J316s DTB rebuilt from
8b282eb9), saved default unchanged. No audio was saved: byte counts only.

This lab unit's internal panel is broken (eDP reads disconnected), so the
indicator cannot be presented and the gate must refuse capture:

| Device | Result | Kernel |
| --- | --- | --- |
| High-Quality Microphone (hw:0,0) | open `EPERM` in 3 ms, 0 bytes | `hpai: capture refused by the display indicator: -19` |
| Low-Power Microphone (hw:0,1, S16_LE 3 ch 16 kHz) | hw_params refused, 0 bytes | `lpai: capture refused by display indicator: -19` |

DT: `apple,hpai-indicator` = dcp@38bc00000, which has
`apple,camera-indicator-surface`. Same boot: no oops, no DART faults, GPU
smoke pass, 3/3 DCPs bound; only aurora-sep-ready.service failed (known on
main, unrelated). Returned to the saved f5f6446c0265 boot: Enforcing,
0 failed units, trial files removed.

Present-before-read timing needs a J316s with a working panel.

[Hardware report](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7516368628)
