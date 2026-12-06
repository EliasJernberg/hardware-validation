# Linux #3568 G17 timeout diagnostics boot and stress results

The PR author reports a J616s (T6040) bridge4 one-shot boot and a 36-minute offscreen GPU soak with zero errors, plus a K114s (T6050) bridge5 one-shot boot past first render and a 7.5-minute lit stress with zero errors. Both kernels used the same Asahi source as `9280c8c1` according to the PR body.

A later K114s run booted a combined one-shot validation kernel at `2afc7246`, built from main `d0684a06` and carrying #3568 source `1aa4169b034e` and four other PRs. The tester ran Vulkan light, heavy, TVB and deferred render workloads at two queue depths, with three repetitions each. The tester reports no timeouts, new kernel errors, SELinux denials or failed units and restored the saved kernel.

These results cover earlier source and ordinary render workloads. The current head `dd70bba6c3a3a70d38140af3fcaf0dbd463e0213` contains a later merge resolution in diagnostics. No run reproduced the timeout and exercised the resample.

[PR test summary](https://github.com/aurora-silicon/linux/pull/3568) · [K114s one-shot report](https://github.com/aurora-silicon/linux/pull/3568#issuecomment-7436712651) · [Cloud build](https://github.com/aurora-silicon/cloud-build/actions/runs/47498815145) · [Current source update](https://github.com/aurora-silicon/linux/pull/3568#issuecomment-7458860711)
