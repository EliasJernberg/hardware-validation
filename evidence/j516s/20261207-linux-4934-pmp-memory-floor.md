# Linux #4934 J516s PMP memory floor

- PR revision: `9252e208ff4b96e4c3a2481fbcc4ef577ec3d86f`.
- Target: J516s T6030/G15S. Tester reports guarded trial kernel `7.3.0-m3fix-m3p156` and restoration to stock.
- Author-reported result: a four-thread 128 MiB copy increased from 30.4 to 129.9 GB/s. P-core pointer chase changed from 289.7 to 119.2 ns per hop. Queued 64 MiB Vulkan copy increased from 30.0 to 135.0 GB/s, and two ray-tracing checks that previously timed out passed. The floor released at idle and during s2idle and re-engaged after resume.
- Scope: feature measurements at the reported trial kernel. The report does not identify its final source SHA.
- Source: https://github.com/aurora-silicon/linux/pull/4934
