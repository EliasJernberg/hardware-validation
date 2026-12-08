# Linux #3602 native compute-queue burst

- [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/linux/pull/3602#issuecomment-7524484224) at `81703beba69dd10a27f86eec2a1817c70bfa0436`.
- Matched-DTB guarded boots from cloud build 48087360971, checksum manifest verified. Tainted evidence: no.

| Mac | GPU | Pipelined compute burst | Health | Saved return |
| --- | --- | --- | --- | --- |
| J700, T8140 | G17P B1 | 64 flushes; 256/256 correct | Zero GPU faults, oops or warnings | SELinux enforcing, zero failed units |
| J413, T8112 | G14G B0 | 64 flushes; 256/256 correct | Zero GPU faults, oops or warnings | SELinux enforcing, zero failed units |

These rows exercised live compute and display across the two tested families. The lab's night settings were reapplied after both saved returns.
