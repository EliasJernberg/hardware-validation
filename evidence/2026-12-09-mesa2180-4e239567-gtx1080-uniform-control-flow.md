# Mesa #2180 GTX 1080 uniform control flow

PASCAL-NVK tested exact `4e2395672a47a2a950d8b634efe7ae672614b11a` on a GP104 GTX 1080 eGPU attached to an x86 host. The userspace A/B used stock Nouveau and matching boot clocks. The exact-head shader ALU workload increased from 1,148.95 to 1,279.9 GFLOP/s across two visits per arm, a gain of about 11.4%. Bandwidth and fill were unchanged in the reported runs.

The exact-head control-flow dEQP-VK list recorded 10,791 passes, zero failures and 4,684 unsupported cases. Mustpass shard 0 recorded 6,521 passes, six existing failures and 9,588 unsupported cases. The captured correctness comparison baseline includes Mesa #2113. The performance comparison above uses the unmodified aurora-wip base. [PR and native receipt](https://github.com/aurora-silicon/mesa/pull/2180)
