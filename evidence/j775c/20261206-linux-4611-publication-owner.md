# Linux #4611 G17 publication owner validation on J775c

The author reports an exact `daddb32255d8fb4ac44ea0cb92136001f172423d` test on M5 Max J775c (G17C B1, default command line, Borealis Mesa 26.3.0-devel). API Vulkan smoke passed 8/8, synchronization smoke 12/12 and timeline semaphore wait 7/7. All three targeted cross-queue and dense synchronization workloads and 17/17 general stress cases passed. The author reports zero GPU faults, errors or warnings and zero failed units. [Exact native report](https://github.com/aurora-silicon/linux/pull/4611).

The same report separately records 708 arm64 Asahi KUnit passes and one skip, including the updated overflow owner-isolation case, along with 470/470 G17 host checks. These checks are separate from the native Vulkan runs. Other G17 boards were outside the reported run. [KUnit and host results](https://github.com/aurora-silicon/linux/pull/4611).
