# Vane #52 phase convolution and edge padding

The contributor reports exact-head native runs at `a046c840a3dd7f7501a04de12f30833edd3a0bfa`. Each machine ran 19 compiler-generated programs and matched the simulator byte for byte. Both kernel journals were reported clean.

| Machine | Kernel | Reported result |
| --- | --- | --- |
| M4 Air (H16) | `7.3.0-air-m4-dc7718206cdb` | 19/19 byte-identical |
| M5 Air (H17) | `7.3.0-air-m5-eb6d9ec180e8` | 19/19 byte-identical |

Review verified the pinned model digest and both source receipt rows. Native results are contributor-reported.

[Exact-head PR report](https://github.com/aurora-silicon/vane/pull/52)
[Exact-head model evidence](https://github.com/aurora-silicon/vane/blob/a046c840a3dd7f7501a04de12f30833edd3a0bfa/Vane/Spec/EVIDENCE.md#L77)
