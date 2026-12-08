# Linux #5196 J516s camera reset and resume

The operator loaded the `apple-isp.ko` built from exact Linux head `09f8475ebbdf915922ed2cd2720dd9dc42837086` on a J516s M3 Pro. The candidate module hash began `4b60e201a0e9`. Three consecutive 30-frame 1080p NV12 captures passed before s2idle, and another 30-frame capture passed after wake. The operator reported zero ISP errors. The focused host ISP suite also passed 33/33. Tainted evidence: no. [J516s exact-head result](https://github.com/aurora-silicon/linux/pull/5196)
