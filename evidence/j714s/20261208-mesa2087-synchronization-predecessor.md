# J714s Mesa #2087 synchronization coverage on the reported build

The contributor reports 180/180 passing dEQP Vulkan cases across 14 single-queue barrier and binary semaphore suites, with zero GPU faults on J714s (T6050, M5 Pro, G17S B1) and kernel `7.3.0-m5-fast`. Cases cover image barriers within and across command-buffer submissions. [Contributor results](https://github.com/aurora-silicon/mesa/pull/2087)

The report names build `1996984b50cb` and describes an identical tree. That build SHA did not resolve in the public repository at readback. The later head `1b58215ca93fbba29cefadbca9b8d6083c28e873` contains additional synchronization changes. The 180-case result remains attributed to the reported build.
