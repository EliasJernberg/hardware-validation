# Mesa #1861 exact-head AGX2 compute on J316s

The reported Vulkan overlay at `787942078a27` ran on J316s (M1 Pro, G13X) with EDGE kernel `7.3.0-f5f6446c0265`. Face Detection rose from 16.3–16.7k on base to 32.3–32.8k at the PR head. Background Blur rose from 16.5–17.9k to 23.0–23.8k. The dEQP-VK compute subset passed 221 cases with four unsupported and zero failures. Kernel GPU fault count was zero.

[Exact-head report](https://github.com/aurora-silicon/mesa/pull/1861#issuecomment-7453898211)
