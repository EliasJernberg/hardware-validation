# Mesa #1861 exact-head AGX2 compute on J473

The reported Vulkan overlay at `787942078a27` ran on J473 (M2 mini, G14G, firmware 27.2) with EDGE kernel `7.3.0-f5f6446c0265`. Face Detection rose from 10.9–11.3k on base to 17.9–20.7k at the PR head. Background Blur rose from 10.6–14.7k to 15.0–18.5k. The dEQP-VK compute subset passed 221 cases with four unsupported and zero failures. Kernel GPU fault count was zero.

[Exact-head report](https://github.com/aurora-silicon/mesa/pull/1861#issuecomment-7453898211)
