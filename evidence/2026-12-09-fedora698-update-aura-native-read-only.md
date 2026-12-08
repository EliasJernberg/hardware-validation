# Fedora Aurora #698 native updater checks

K114s and J615 checked exact `c2e3a81707aacc108ffcfcea9a7f87c564438a53`
on native ARM64 Fedora 45 with SELinux enforcing. Shell syntax checks,
181/181 boot-chain tests, and 64/64 updater and repair tests passed on
both boards. Live read-only DT lookup used the legacy property on K114s
and accepted both spellings on J615. Neither trial installed a package
or rebooted, and neither added failed units.

J473 passed updater shell syntax and all 50 focused updater tests. Its
full suite had 1,119 successful non-skipped tests and one top-bar test
failure because Node was unavailable. J700 and J616s passed updater
shell syntax. The existing J713 result covers a separate native run.

[K114s and J615 receipt](https://github.com/aurora-silicon/fedora-aurora/pull/698#issuecomment-7518745624) · [J473, J700 and J616s receipt](https://github.com/aurora-silicon/fedora-aurora/pull/698#issuecomment-7519041332)
