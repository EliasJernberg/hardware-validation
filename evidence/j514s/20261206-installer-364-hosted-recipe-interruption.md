# Installer #364 hosted test of the J514s firmware recipe

A hosted macOS arm64 VM ran the AuroraFirmware extraction APIs from installer `de18d88b709750accc0c150a7d55355dca5d998f` using the J514s restore-image recipe. The clean run checked 14 ranges and produced 47 files. After an eight-second network interruption, the same file digests were recovered. A longer interruption exhausted the retry budget and returned a transient network error, allowing the installer to classify the pause as an interrupted download.

This is a hosted transport result for the J514s recipe. The run did not install on a physical J514s or exercise the installer UI and disk workflow.

[Contributor result](https://github.com/aurora-silicon/aurora-installer/pull/364#issuecomment-7450187288) · [Hosted harness run](https://github.com/aurora-silicon/aurora-installer/actions/runs/47598352622)

A second hosted harness run from the same installer head also passed clean fetches of the J713 recipe (15 ranges, 68 files) and J316s recipe (10 ranges, 86 files) with matching digests and zero retries. Neither additional recipe ran through an interrupted transfer or a physical install. [Additional recipe results](https://github.com/aurora-silicon/aurora-installer/pull/364#issuecomment-7450351262)
