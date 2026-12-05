# Vane #38 strict general views and wide constants on H16 and H17

The author reports exact Vane `409ac9c4bdb5c9513b7b4729b2d9138f627b940f`
running live on M4 Air H16 (`7.3.0-air-m4-dc7718206cdb`) and M5 Air H17
(`7.3.0-air-m5-eb6d9ec180e8`). Both machines ran five ONNX workloads
compiled with `--strict-verified`. All five outputs matched `vane sim-hwx`
bit for bit on both systems and matched each other. The tester reported
a clean kernel journal.

The five workloads exercise strided H/W slicing, three-input H concat,
three-input W concat, and width-256 and width-192 materialized constants.
These runs cover the combinations listed in the PR.

[Exact native tests in the PR](https://github.com/aurora-silicon/vane/pull/38).
