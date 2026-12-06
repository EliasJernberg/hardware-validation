# J616s profile of prior G17 client charging

The [Linux #4879 author](https://github.com/aurora-silicon/linux/pull/4879)
reports profiling the earlier #3956 implementation on J616s using
kernel m4.251 during the glmark2 scenes discussed in #4754.
Memory-cgroup charging, the object pool and pool reaping accounted
for under 0.5% of CPU profile samples combined. This profile predates
#4879. Throughput and memory-cgroup behavior at the #4879 head
remain unverified by this trial.
