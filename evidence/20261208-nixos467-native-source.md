# NixOS #467 source validation on K114s and J413

The contributor reports native aarch64 source validation at NixOS revision `bc9289e7c448996c1fb393e7826a7073aac3fed6`. Both K114s (T6050) and J413 (T8112) verified the Mesa and Mesa Edge pins at `bec7272ac66b` and passed all 56 scoped Python tests covering sources, tracking, prefetch, Flatpak, FEX and kernel configuration.

The report covers source and test execution on the two Macs. It supplies no installed-package activation or graphics workload result.

[Contributor report](https://github.com/aurora-silicon/nixos-aurora/pull/467#issuecomment-7492218916)
