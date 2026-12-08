# Glass #49 contributor Windows boot on J514s

The contributor reported booting and running Windows 11 with the proposed
drivers on their J514s MacBook Pro (14-inch M3 Pro, Mac15,6, 18 GB). The
battery level intermittently dropped to very low and then recovered. The
report names passing host tests for AppleAic, AppleNvme, AppleSmcGpio,
AppleMtpHid and AppleTypeC.

The report did not identify the tested commit, Windows build, installed
driver build or boot-chain revisions. The PR opened at `22bff7cfd46e`.
Exact-head qualification and other-board regression checks are outstanding.

[Contributor boot and test report](https://github.com/aurora-silicon/Glass/pull/49)
