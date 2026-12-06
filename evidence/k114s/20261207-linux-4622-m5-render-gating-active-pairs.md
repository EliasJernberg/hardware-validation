# Linux #4622 M5 active-pair render gating on K114s

The tester reports booting exact PR head `b38bc248259f1e88292e9401cc2a258410cd3c22` on K114s M5 Pro (`7.3.0-g17fix2+`, G17S firmware 27.2, 2 ms idle delay). The result is specific to this configuration.

The run completed 10,460 pixel-verified render pairs, including 4,160 pipelined pairs sweeping the 1.0–3.5 ms idle boundary and 2,000 back-to-back pipelined pairs. It also completed 60 Borealis Vulkan bursts and about 39 minutes of Ptyxis redraw testing. The tester reports zero render timeouts, GPU faults and kernel warnings, all 15 CPUs online, SELinux enforcing and zero failed units. The PR comment supplies the result and does not link a kernel package digest or raw logs.

[Exact-head report](https://github.com/aurora-silicon/linux/pull/4622#issuecomment-7459727633)
