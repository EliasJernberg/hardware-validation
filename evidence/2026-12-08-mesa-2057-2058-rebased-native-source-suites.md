# Mesa #2057 and #2058 native AGX source tests

The contributor reported M4 Pro native test runs after rebasing both changes onto aurora-wip 104d7068.

- Mesa #2057 at 4a33c6c74606ab317cecb1de903db1dd43ed7f90: all 38 SpillRepeatPair cases and all 335 Asahi suite cases passed. The subsequent head df9dd921e036c917f845183bf95d9677d9551be2 has a different agx_spill.c blob, so this result stays with the earlier head.
- Mesa #2058 at fb92fefa245c087e84b51167f8b4c2fc035e9c3e: all 335 Asahi suite cases passed.

These are native source-test reports. The previous J615 and K114s live overlays used older revisions, and exact live overlay results for the current heads are still due.

[Contributor's Mesa #2057 result](https://github.com/aurora-silicon/mesa/pull/2057#issuecomment-7487536063)
[Contributor's Mesa #2058 result](https://github.com/aurora-silicon/mesa/pull/2058#issuecomment-7487536936)
