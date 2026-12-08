# SpeakerGuard #373 native session suite on J473 and J700

Exact candidate `650d25fcdf2e2c9ccae91b1f0c491da3d5a1c6c0` was tested on aarch64 with Python 3.15.2. The operator ran the tests silently, with no reboot and no playback. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/speakerguardd/pull/373#issuecomment-7526038007)

| Mac | SoC | Results |
| --- | --- | --- |
| J473 | T8112 | Python compile passed. Full session suite completed 425 cases with one skipped and zero failures. The card removal, unreadable-card and reopen-under-new-number cases passed. |
| J700 | T8140 | Python compile passed. The focused session file passed 88/88. The full session suite completed 425 cases with six skipped and zero failures. |

These results supplement the [K114s and J700 focused session tests](2026-12-09/speakerguardd-373-k114s-j700.md).
