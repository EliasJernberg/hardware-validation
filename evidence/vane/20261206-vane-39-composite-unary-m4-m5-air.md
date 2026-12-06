# Vane #39 composite unary ops and no-op views on M4 and M5 Air

The contributor reported running exact Vane `fa3a6112e4e00f4ea1e342e92c4263a894586bdb` on M4 Air (H16, kernel `7.3.0-air-m4-dc7718206cdb`) and M5 Air (H17, kernel `7.3.0-air-m5-eb6d9ec180e8`). All five strict-verified ONNX workloads matched the simulator byte-for-byte on both systems. The M5 Air output also matched the M4 Air output. The contributor reported clean kernel logs.

[Contributor report](https://github.com/aurora-silicon/vane/pull/39)
