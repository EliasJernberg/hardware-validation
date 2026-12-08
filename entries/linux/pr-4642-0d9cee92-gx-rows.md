# Linux #4642 two-family display admission and restore

- PR https://github.com/aurora-silicon/linux/pull/4642
- Exact head `0d9cee92b933b66a70baad8704956b63679f2feb`. GX-ROWS tested 2026-12-09 AEDT.
- Single-PR cloud build 48068328421. Tested `vmlinuz-7.3.0+` SHA-256 prefix `62f07990187e` with the artifact checksum manifest verified.
- Guarded one-shot bare-metal boots used matched DTBs. Tainted evidence: no.

| Mac | SoC | Matched DTB | Boot | Display result | Restore |
| --- | --- | --- | --- | --- | --- |
| J616s, MacBook Pro 16-inch M4 Pro | T6040 | `t6040-j616s.dtb` | 35 s | DCP handoff accepted, `card2-eDP-1` connected and enabled, render node present | Saved kernel, zero failed units |
| J700, MacBook Neo | T8140 | `t8140-j700.dtb` | 31 s | DCP drivers bound, `card1-eDP-1` connected and enabled | Saved kernel, zero failed units |

Both trials reported zero oops or warnings. Both hosts returned to `7.3.0-669c36d9743b-47910677095.1-aurora-edge` and the lab's night settings were reapplied.

The supplied rows establish display boot and restore on these two boards. The firmware version, brightness adjustments, flip completion and hotplug results needed for the 27.3-specific qualification are absent from the receipt.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/linux/pull/4642#issuecomment-7522071462)
