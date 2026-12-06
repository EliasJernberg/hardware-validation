# Mesa #1964 descriptor search on J615

- Target: MacBook Air M3, J615, G15G.
- Workload: gpubench-vk compute.desc_search. The issue reports Vulkan/GL overlay comparisons on the shipped Linux f5f6446c.
- Result: Shipped Mesa d1c183b2 took 387 us per submit at depth 1 and 386–390 us at depth 4. Mesa 509dea46 took 443 us and 426–441 us. The later d474c409 overlay showed 443 us and 425–443 us. The reporter verified the output and saw zero GPU faults.
- Scope: Userspace overlay observations; no distribution package installation test.
- Source: https://github.com/aurora-silicon/mesa/issues/1964
