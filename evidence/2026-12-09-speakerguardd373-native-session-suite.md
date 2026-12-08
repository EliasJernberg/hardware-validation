# SpeakerGuard #373 native session suite on J473 and J700

Exact candidate `650d25fcdf2e2c9ccae91b1f0c491da3d5a1c6c0` was tested on aarch64 with Python 3.15.2. The operator ran the tests silently, with no reboot and no playback. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/speakerguardd/pull/373#issuecomment-7526038007)

| Mac | SoC | Results |
| --- | --- | --- |
| J473 | T8112 | Python compile passed. Full session suite completed 425 cases with one skipped and zero failures. The card removal, unreadable-card and reopen-under-new-number cases passed. |
| J700 | T8140 | Python compile passed. The focused session file passed 88/88. The full session suite completed 425 cases with six skipped and zero failures. |

These results supplement the [K114s and J700 focused session tests](2026-12-09/speakerguardd-373-k114s-j700.md).

## J616s hibernation follow-up

**Stock helper, cycles 6 and 7.** The operator corrected the earlier attribution. The bind mount targeted a stale installation path, so both trials used the stock helper. The AOP reprobe hung and the Mac reset during the earlier trial. The later trace showed the stock helper repeatedly reading a removed control without closing it. [Path correction](https://github.com/aurora-silicon/speakerguardd/pull/373#issuecomment-7527172591)

**Candidate Card code, corrected installation.** The operator ran installed SpeakerGuard `5144ca72` with the candidate Card code active at the unit's path, on Linux `0eba4c1a` with the default hung-task panic setting. The resume-from-disk trial survived the 335-second observation window. The helper closed the old control, the AOP reprobe completed, and the helper reopened the card under its new control number before protection became ready. GPU smoke passed, the saved default was restored, and the owner returned the PR to ready for review. [Candidate verification](https://github.com/aurora-silicon/speakerguardd/pull/373#issuecomment-7527571523)
