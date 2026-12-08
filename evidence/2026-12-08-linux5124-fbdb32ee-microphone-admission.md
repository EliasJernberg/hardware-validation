# Linux #5124 microphone admission after the stop-confirmation fixes

MIC-HQ-CORE and MIC-HQ-PRONEO tested guarded one-shots at
`fbdb32eefb0f7ca5269ba8ad697d525d1b16d791` with matching DTBs.
Times below are milliseconds from request to indicator presentation
and first userspace read. All captured audio was discarded.

| Mac | Array present → first read | Low-power present → first read | Array resume |
| --- | --- | --- | --- |
| J616s | 4.977 → 20.700 | 5.846 → 275.066 | Fresh presentation before capture after a 12-second s2idle |
| J700 | 17.207 → 33.922 | 13.940 → 290.657 | Fresh presentation 11.867 ms after wake; first read 16.225 ms later |
| K114s | 6.088 → 23.964 | — | Fresh presentation 6.758 ms after wake; first read 17.508 ms later |

With the panel off, every tested open returned `EPERM` without a
presentation or read. On J616s the mixed indicator presented before
array admission, and all five array open/close cycles re-admitted.

J616s and the tested J700 run returned to the saved boot and verified it.
The K114s trial added pstore/ramoops on its one-shot entry and stayed
running for hands-on viewing with the saved default preserved. Saved
return was still pending for that run. J616s reported five USB-C
controller errors on the gadget port and no oops or DART faults. K114s
reported DCP AFK messages also seen on its baseline and no oops.

The admission results are separate from the reported J700 split-colour
rendering issue with the camera active.

[J616s exact-head hardware report](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7511085296)

[Three-machine hardware summary and open rendering follow-up](https://github.com/aurora-silicon/linux/pull/5124)
