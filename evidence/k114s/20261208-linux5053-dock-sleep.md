# Linux #5053 K114s dock deep-sleep report

The contributor reports K114s (T6050) testing with local kernel `7.3.0-t6050cio+` based on main `8268567f5e02`. The report links Linux #5053 and gives no tested kernel commit separate from its base, so source identity to the PR head is unverified.

After an RTC1-triggered deep-sleep cycle, the left-back USB4 port shut down and restarted, restoring the dock's tunneled NVMe, network adapter and 15 USB devices. In a separate RTC1 deep-sleep cycle, the right port kept its router and tunnels in place and restored the tunneled devices on wake. The contributor reports zero warnings, bugs, external aborts and GPU timeouts across the boot. No external DisplayPort monitor was attached.

[Contributor result and build scope](https://github.com/aurora-silicon/linux/pull/5053)
