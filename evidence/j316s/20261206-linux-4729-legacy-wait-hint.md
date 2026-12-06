# Linux #4729 legacy syncobj wait hint A/B on J316s

The author reports a one-shot J316s (M1 Pro, firmware 13.5) comparison at `02060ad01396` against control base `b9ffacbcf845`, with matching kernel configuration, DTB and default command line. Depth-one submissions improved from 236 to 207 microseconds for compute.light and from 1639 to 1435 microseconds for compute.conv2d. The compute CTS run passed 221 cases with no failures or GPU fault lines on either kernel.

This report covers the author's throughput and compute smoke. Power with concurrent paced clients remains open.

[Author's hardware report](https://github.com/aurora-silicon/linux/pull/4729)
