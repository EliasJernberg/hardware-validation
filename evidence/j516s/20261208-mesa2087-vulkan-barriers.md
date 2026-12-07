# J516s Mesa #2087 synchronization and blit regression

The contributor verified `1b58215ca93fbba29cefadbca9b8d6083c28e873` in a native arm64 release build on J516s (T6030, M3 Pro, G15S B1) with stock kernel `7.3.0-f3822`. Mesa reported `git-1b58215ca9`. All 13 unit suites passed, including 4,602/4,602 prior-stream, 1,655/1,655 stamp, 208/208 barrier and 152/152 resolve-fold checks. [Contributor results](https://github.com/aurora-silicon/mesa/pull/2087#issuecomment-7492496915)

Live Vulkan passed 210/210 synchronization cases across barriers, binary semaphores and events, plus 6/6 supported blit scaling and offset cases with three unsupported. The contributor reported zero new GPU faults.
