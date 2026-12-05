# Fedora #647 exact Plymouth RPM on J316S

Exact Fedora commit .
On native arm64, the F44 and F45 Plymouth theme RPMs from run
 both passed the installation transaction dry run. The payloads
were byte-identical and included all ten theme files, the dracut module,
helper and configuration. All eight PNGs were valid at their declared sizes.
The six prompt assets were present together with the Plymouth script and its
dracut references. The machine remained on the saved
 kernel with SELinux Enforcing
and zero failed units. The run exercised the package contents and did not
exercise an installed LUKS boot.

[Exact F44/F45 native package and transaction report](https://github.com/aurora-silicon/fedora-aurora/pull/647#issuecomment-7446576931).
