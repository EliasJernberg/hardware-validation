# Fedora #695 native Steam OpenAL dependency

The contributor reproduced a Steam startup failure on J773g (M4 Mac
mini, native ARM64), where the Steam UI module required
`libopenal.so.1`. Installing Fedora's `openal-soft` made the client
start. The contributor also reported 86 passing spec and repository
closure tests at `41ec9231eb2a8703ff60632aeae6a68873da7379`, which
adds the runtime dependency and increments the package release.

The reported native check installed the missing dependency directly.
The receipt does not describe a fresh install of the rebuilt wrapper.

[Contributor's J773g and exact-head test report](https://github.com/aurora-silicon/fedora-aurora/pull/695)
