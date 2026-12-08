# Aura #738 Stage 2 non-regression on J700 and J616s

GX-ROWS built exact Aura `eab1bc6be4c678556775dd93d0183aae9fe21c01`. The artifact hash matched on both Macs. The owner reported 12/12 ANE preload and T8152 DT unit tests passed.

| Mac | Trial boot | Saved return |
| --- | --- | --- |
| J700 | cfb54bb9 | 2d553fd6 |
| J616s | a91fa2d4 | 24602809 |

Both guarded Stage 2 boots reached Linux with zero kernel errors, zero failed units and SELinux enforcing. Saved boot entries and binaries were restored and trial markers were clear. This entry records only the tested Stage 2 configurations. The direct T8152 ANE behavior is in the PR author's separate hardware account. [GX-ROWS Stage 2 results](https://github.com/aurora-silicon/aura/pull/738#issuecomment-7532258211) · [PR scope](https://github.com/aurora-silicon/aura/pull/738)
