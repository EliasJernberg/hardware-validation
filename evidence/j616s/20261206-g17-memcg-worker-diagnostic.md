# J616s G17 memory cgroup worker diagnostic

The Linux #3956 author reports testing a memory-capped Vulkan CTS run on the
J616s M4 Pro. Their diagnostic attributed the sampled root-cgroup allocations
to unbound workqueue workers while system shmem rose above the combined memory
cgroup counters. The root charges stopped when the test cgroup was stopped.

This observation predates the worker charge fix. Its published report gives
no tested kernel SHA. The proposed change covers one identified worker
allocation path. A native memory-capped run at the PR head remains open.

[Author's J616s diagnostic and patch scope](https://github.com/aurora-silicon/linux/pull/3956)
