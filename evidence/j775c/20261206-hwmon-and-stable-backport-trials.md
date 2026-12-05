# J775c hwmon and Linux stable backport trials

These three author reports describe Linux 7.3.0 trials on a J775c Mac Studio
M5 Max. Each trial used a separate kernel from the corresponding PR head.

- The #4551 trial matched the sensor and fan nodes in the candidate DTB. The
  author read four power channels and thermal pressure, set both fan targets and
  verified an explicit hand-back to automatic SMC control. The trial did not
  exercise temperature guard behavior or automatic lease expiry on the candidate
  kernel. [Author's hwmon trial](https://github.com/aurora-silicon/linux/pull/4551)
- The #4552 trial built and booted the three `mm/` patches under a multi-VM KVM
  workload with KSM enabled. [Author's memory-management trial](https://github.com/aurora-silicon/linux/pull/4552)
- The #4553 trial ran concurrent KVM guest workloads with 32-way fan-out, burst
  guest creation, and pause/resume. [Author's KVM trial](https://github.com/aurora-silicon/linux/pull/4553)
