# J700 Stage 2 internal-panel regression at aura #335 exact head

The [aura #335 hardware row](https://github.com/aurora-silicon/aura/pull/335#issuecomment-7467481492)
tested `ESP_STAGE2=1` `aura.bin` (`a1c4a6144fba`, exact head
`e5d44b2f70771d316b2ab2807df15e18e3460a6f`) swapped onto the J700 live Stage 2
(candidate `e59e2861386f`, live DTB/U-Boot/trailer unchanged) via guarded
`aura-try` one-shot on kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`.
Booted `1.0.0b19-84-ge5d44b2f`, both DCPs bound, `eDP-1` connected/enabled
(`2408x1506`), `neo-wifi0` UP, `renderD128` up, `0` kernel errors, `Enforcing`,
`0` failed units; restored to production Stage 2 (`dc8bc1dbad1c` unchanged).
