# Linux #5149 exact-source native AOP host tests

J700 and J316s ran the native ARM64 tests from exact PR head `1ec3d6e2a4c5cb8936715e59538c6970c58f4e22` on their installed kernels. AOP audio-open passed 11/11 on each host, and capture activity passed, including the boot-flag case that leaves the display slot unclaimed. The runs were silent. The live camera and microphone trials used staging kernel `56a1ba1b6c58` and have separate receipts. Tainted evidence: no. [Exact-head report](https://github.com/aurora-silicon/linux/pull/5149#issuecomment-7540599728)
