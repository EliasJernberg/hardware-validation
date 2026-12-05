# NixOS #459 Stage 2 fixtures on J473 and J616s

The lab report identifies NixOS `ef2f4e810005317d8c15095d1ac0df66824f8a22` and kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` on J473 (M2 T8112) and J616s (M4 Pro T6040). Both passed all 165 vendored Stage 2 bootchain fixtures with SELinux Enforcing and zero failed units. The commands operated on temporary fixtures and the tester cleaned up the trial files. [Native ARM64 receipts](https://github.com/aurora-silicon/nixos-aurora/pull/459#issuecomment-7444574918).

The `test_nixos_stage2.py` live Fedora invocation saw the host device tree in one pre-existing refusal case. The standalone 165-case result covers mocked ESP and trial-marker behavior. A guarded NixOS boot remains outside this receipt's scope.
