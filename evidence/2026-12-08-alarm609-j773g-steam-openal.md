# ALARM #609 native Steam OpenAL dependency on J773g

The contributor tested package source `71aa709527e9d5379780a30539084be5b4dd9043`
on native ARM64 ALARM on J773g (M4 Mac mini), booted on `7.3.0-j773g-egpu+`.
Before installing OpenAL, the Steam UI module linked against missing
`libopenal.so.1`, and Steam exited 255. After manually installing the
ALARM `openal` package, the dependency check reported zero missing
libraries and native Steam launched through client service connection.

This is a before-and-after dependency check. The recipe adds the
dependency and increments the package release.

[Contributor's J773g hardware receipt](https://github.com/aurora-silicon/alarm-aurora/pull/609)

GX-ROWS independently checked the same recipe on J473 (M2, native
ARM64). The PKGBUILD passed the shell syntax check, and sourcing the
recipe confirmed `openal` in the package dependencies. The run was
read-only and covered recipe metadata.

[Exact-head J473 verification](https://github.com/aurora-silicon/alarm-aurora/pull/609#issuecomment-7512823725)
