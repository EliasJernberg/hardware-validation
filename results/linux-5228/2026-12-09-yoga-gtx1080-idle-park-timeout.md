# Linux #5228 GTX 1080 idle memory-clock park timeout

The Yoga GTX 1080 (GP104) operator tested Linux `436eb5930b8597e1267b2857606c0223092bd4a1` after restoring and confirming the 411 MHz idle memory clock. The exact candidate loaded, trained to 3,337 MHz, and timed out waiting for idle park after 48 seconds. The preceding control parked at 411 MHz. Stock was restored after the trial. Tainted evidence: no. [Tested head and landing](https://github.com/aurora-silicon/linux/pull/5228)

The operator traced the timeout to the run-queue idle check treating a resident valid channel as busy. The behavior was refusal to lower the memory clock. This failure supersedes the earlier trial with inherited high memory clock and does not change the separate passing native host tests. [Native host-test scope](2026-12-09-j473-j316s-436eb593.md)
