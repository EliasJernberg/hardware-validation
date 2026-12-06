# Linux #4756 PMGR policy regression check on J773g

The contributor reports J773g Mac mini M4 (T8132) with macOS 27.2
firmware at Linux `abbf4f469fb01fe6cbfc480cd53a298a30541ab2`.
The report lists hashes for the kernel image, modules and the three
compiled DTBs. The aura build is unspecified.

- The PMGR handoff reported 105 policy properties and zero supplied
  platform nodes. The DP connector remained connected, PCIe
  registered deep-sleep recovery, and systemd reported zero failed units.
- One real deep-sleep cycle completed, with no new warnings or errors.

The J773g run covers regression on an unchanged desktop path.
J715 USB4 and docked deep sleep remain untested in this report.

[J773g test report](https://github.com/aurora-silicon/linux/pull/4756)
