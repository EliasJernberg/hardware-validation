# Linux #4622 M5 render power-gating result on K114s

Noremacam reports a K114s M5 Pro boot of exact kernel head
`2bd630d1d4de9bb484c9bda6788e89aaf8bdb6f1` (`7.3.0-g17fix+`).
A 34+ minute 10 Hz Ptyxis redraw run and one s2idle suspend/resume via RTC
completed with zero reported G17 render timeouts and zero crashes.
SELinux was Enforcing.

The earlier diagnostic kernel was main plus #4539 (`7.3.0-g17debug+`).
It recorded four G17 render timeouts in 8–15 minute runs, each with only the
tiler phase completed. The earlier kernel and workload are an observational
comparison. The PR does not include a boot log or kernel package digest.
Coverage is limited to K114s and this s2idle scenario.

[Exact-head report from the tester](https://github.com/aurora-silicon/linux/pull/4622).
