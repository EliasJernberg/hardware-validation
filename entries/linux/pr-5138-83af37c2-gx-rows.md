# Linux #5138 Apple Silicon kernel boot and Nouveau packaging

- PR https://github.com/aurora-silicon/linux/pull/5138
- Exact head `83af37c241dbc01c9859b367b7b72b20884770f0`. Single-PR cloud build 48077697254, kernel SHA-256 prefix `13785acdfe32`, checksum manifest verified.
- GX-ROWS ran matched-DTB guarded one-shot boots on 2026-12-09 AEDT. Tainted evidence: no.

| Mac | SoC | Boot | Result | Restore |
| --- | --- | --- | --- | --- |
| J700, MacBook Neo | T8140 | 30 s | Nouveau module packaged, built-in eDP enabled, render node present | Saved kernel, zero failed units |
| J713, MacBook Air 13-inch M4 | T8132 | 61 s | Nouveau module packaged, built-in eDP enabled, render node present | Saved kernel, zero failed units |

Both boots had SELinux enforcing and zero oops or warnings. These rows cover kernel boot and module packaging on Apple Silicon. The GTX 1080 boost and thermal measurements are separate Yoga results.

[Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/linux/pull/5138#issuecomment-7522630565)
