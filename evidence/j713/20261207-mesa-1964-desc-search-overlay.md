# Mesa #1964 descriptor search on J713

- Target: MacBook Air M4, J713, G16.
- Workload: gpubench-vk compute.desc_search. The issue reports Vulkan/GL overlay comparisons on the shipped Linux f5f6446c.
- Result: Mesa 509dea46 achieved 0.95x at depth 1 and 0.88x at depth 4 versus shipped Mesa. Depth-four time increased from 428 us to 486 us per submit. The reporter used the same benchmark method as the J615 comparison.
- Scope: Userspace overlay observations; no distribution package installation test.
- Source: https://github.com/aurora-silicon/mesa/issues/1964#issuecomment-7463239206
