# NixOS #474 Nightly kernel pin checks on K114s

K114s (T6050) ran the native AArch64 kernel, source and pin checks for NixOS PR head `a6a0cebfa3b141981e80f573ee2e1799c4231c36`. The running kernel was `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`.

All 30 scoped tests passed. The run checked the source pin, provenance and vendored config for kernel `84734bd09c79f298a478c7483a1ba611621d6964`. The booted system remained on its existing kernel. The receipt covers source and config tests. A native boot of a package built from the NixOS PR remains outside this run's scope.

[Contributor's K114s and J413 receipt](https://github.com/aurora-silicon/nixos-aurora/pull/474#issuecomment-7491893269)
