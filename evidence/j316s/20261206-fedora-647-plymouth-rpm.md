# Fedora #647 exact Plymouth RPM on J316S

Exact Fedora commit `639876bcaee3cf45ef0f6708a5e45259524cfa1d`.
On native arm64, the F44 and F45 Plymouth theme RPMs from run
`47574157442` both passed the installation transaction dry run. The payloads
were byte-identical and included all ten theme files, the dracut module,
helper and configuration. All eight PNGs were valid at their declared sizes.
The six prompt assets were present together with the Plymouth script and its
dracut references. The machine remained on the saved
`7.3.0-f5f6446c0265-47515862135.1-aurora-edge` kernel with SELinux Enforcing
and zero failed units. The run exercised the package contents and did not
exercise an installed LUKS boot.

[Exact F44/F45 native package and transaction report](https://github.com/aurora-silicon/fedora-aurora/pull/647#issuecomment-7446576931).
