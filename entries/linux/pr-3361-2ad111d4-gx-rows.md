# Linux #3361 two-family fixed-refresh display smoke test

- PR https://github.com/aurora-silicon/linux/pull/3361
- Exact head `2ad111d433478a1d75f1e72c22dcb3665ef42849`. Single-PR cloud build 48071258411, kernel SHA-256 prefix `7dbc18034bec`, checksum manifest verified.
- GX-ROWS ran matched-DTB guarded one-shot boots on 2026-12-09 AEDT. Tainted evidence: no.

| Mac | SoC | Boot | Built-in panel | VRR | Restore |
| --- | --- | --- | --- | --- | --- |
| J700, MacBook Neo | T8140 | 31 s | Connected and enabled, 2408×1506 | `vrr:0` | Saved kernel, zero failed units |
| J615, MacBook Air 15-inch M3 | T8122 | 32 s | Connected and enabled, 2880×1864 | `vrr:0` | Saved kernel, zero failed units |

Both boots exposed a render node and reported zero oops or warnings. These are fixed-refresh regression results on non-ProMotion panels.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/linux/pull/3361#issuecomment-7522561741)
