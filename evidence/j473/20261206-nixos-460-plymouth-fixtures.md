# NixOS #460 Plymouth regression fixtures on J473 and J616s

The lab report identifies exact NixOS source `d7c5e7e6d1f8acceb8f8052a6bb5c8f07cb1da9d` and kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` on J473 (M2 T8112) and J616s (M4 Pro T6040). Each machine passed 11/11 read-only ARM64 theme tests. The tests covered the `aurora-plymouth` geometry helper and both prompt state transitions in `aurora.script`. Both machines reported SELinux Enforcing and zero failed units, and the tester cleaned up the trial files. [Native ARM64 receipt](https://github.com/aurora-silicon/nixos-aurora/pull/460#issuecomment-7444575218).

The separate Plymouth/Xvfb run reported zero residual bullet pixels after both submissions and an empty retry. The attended NixOS LUKS boot remains the end-to-end test for passphrase rejection and acceptance. [Plymouth/Xvfb report](https://github.com/aurora-silicon/nixos-aurora/pull/460).
