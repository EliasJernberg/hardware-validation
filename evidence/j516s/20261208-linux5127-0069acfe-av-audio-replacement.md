# Linux #5127 AV audio replacement on J516s

The contributor tested `0069acfe7c6b248f8838a5fed1b11d17c172faad` on a
J516s M3 Pro using kernel `7.3.0-m3p4986+` with `kunit.enable=1`.
`apple-av-audio-lifetime`, `apple-av-native-audio` and all 26 `apple-dcp-*`
KUnit suites passed. The internal display was live at 3456×2234 and one
s2idle cycle passed with no new warnings.

The source-side checks passed 109 Apple DCP Host tests, including the three
firmware-27 audio replacement cases. The external DCP startup test also
passed. The report covers native J516s regression checks and Host fixtures;
T8112 HDMI replug was outside the native run.

[Contributor verification](https://github.com/aurora-silicon/linux/pull/5127)
