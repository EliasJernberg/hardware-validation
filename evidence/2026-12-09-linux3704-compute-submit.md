# Linux #3704 matched-DTB native compute submit

Exact Linux `834b02d1e4c4047fd9eaf9a1741eafd6022be3b3` was tested using the checksum-verified kernel and matched DTBs from cloud build `48083662302`. Tainted evidence: no. [Exact-head GX-ROWS receipt](https://github.com/aurora-silicon/linux/pull/3704#issuecomment-7525000603)

| Mac | GPU | Trial and workload | Saved return |
| --- | --- | --- | --- |
| J700 | G17P B1 | Boot `0fc48f74`. Sixteen sequential compute submissions, 256/256 values correct, zero GPU faults or kernel warnings. | Boot `d6b10236`, SELinux enforcing and zero failed units |
| J616s | G16S B1 | Boot `7335e26f`. Sixteen sequential compute submissions, 256/256 values correct, zero GPU faults or kernel warnings. | Boot `6e2d35d6`, SELinux enforcing and zero failed units |
