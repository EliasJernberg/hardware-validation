# Installer #364 hosted test of the J514s firmware recipe

A hosted macOS arm64 VM ran the AuroraFirmware extraction APIs from installer `de18d88b709750accc0c150a7d55355dca5d998f` using the J514s restore-image recipe. The clean run checked 14 ranges and produced 47 files. After an eight-second network interruption, the same file digests were recovered. A longer interruption exhausted the retry budget and returned a transient network error, allowing the installer to classify the pause as an interrupted download.

This is a hosted transport result for the J514s recipe. The run did not install on a physical J514s or exercise the installer UI and disk workflow.

[Contributor result](https://github.com/aurora-silicon/aurora-installer/pull/364#issuecomment-7450187288) · [Hosted harness run](https://github.com/aurora-silicon/aurora-installer/actions/runs/47598352622)
