# Linux #3704 compute submission on J775d

The tester reports using Linux #3704 head `30209c128cce7dc4185ea436b1ddc654f79484e2` on main `254154c4fbe5` with #3989, kit `pr3704-1` identified as `ef86a5860e925f1f`, the 27.2 stub, Aura `90b2157a` and Mesa `6afd37b570`. The combined kit commit was unavailable through upstream GitHub. This run predates the command-zero restart fix at `cf209f6d`.

The dual-die GPU initialized in 67 seconds versus 70 seconds for the baseline kit. Vulkan smoke passed 8/8, compute pipelines passed 80/80 with one unsupported case, and the timeline semaphore cases passed 7/7. All five concurrent test processes exited successfully. The tester reported zero GPU faults, timeouts, resets or warnings and no new kernel errors. Two units failed on both arms with the read-only root. Memory-limit saturation and command-zero restart behavior were outside the run.

[Tester report](https://github.com/aurora-silicon/linux/pull/3704#issuecomment-7454666758)
