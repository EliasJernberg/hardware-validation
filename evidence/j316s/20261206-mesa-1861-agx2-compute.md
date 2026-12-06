# Mesa #1861 AGX2 compute and Vulkan smoke on J316s

The author reports a process-local Vulkan overlay on J316s (M1 Pro, G13X) running kernel `7.3.0-f5f6446c0265`. The test used an equivalent patch series rebased on `25cd82fa`. The compute subset passed 221 Vulkan conformance cases, with four unsupported and zero failures or kernel GPU faults.

In the reported ABBA comparison, the complete series raised Face Detection from 16.6–16.7k to 32.1–32.4k and Background Blur from 16.8–17.1k to 23.9–24.3k. This receipt records the equivalent-tree run. Exact pull-request-head testing remains outstanding.

[Author test report](https://github.com/aurora-silicon/mesa/pull/1861)
