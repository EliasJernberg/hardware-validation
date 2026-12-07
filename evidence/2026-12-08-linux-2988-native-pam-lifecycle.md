# Linux #2988 sandboxed PAM lifecycle on K114s and J615

GX-ROWS tested exact head `06390ad8d407fea8b686e8c9ba69df3345c5db78` natively on K114s (T6050) and J615 (T8122), both running `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`. Shell syntax and the package source checksum matched on both machines.

Each machine passed all four isolated PAM fixtures. The setup preserved the distribution stack and a pre-existing unmarked configuration. Removal preserved administrator edits and cleaned up generated configuration when it was safe to do so. The runs used temporary mount namespaces and left the host PAM files unchanged.

This receipt covers package and configuration lifecycle behavior. Live fingerprint authentication was outside these runs.

[GX-ROWS exact-head hardware result](https://github.com/aurora-silicon/linux/pull/2988#issuecomment-7489230406)
