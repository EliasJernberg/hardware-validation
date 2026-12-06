# J714s Linux #4908 RTKit notification benchmark

The [contributor](https://github.com/aurora-silicon/linux/pull/4908) reports an A/B trial on J714s (M5 Pro, G17S B1) with the same WS39 Mesa ICD and 2560×1440 headless workload. The candidate was pre-rebase Linux `9d0ee2657659`, compared with `1279acbbcab7`. The PR head at publication is `d51cec4b5eddb0472754b2d13c203c242f270131`.

In `gpubench-vk`, compute-light latency moved from 17.61 to 16.98 µs at depth four and from 13.97 to 13.29 µs at depth sixteen. The contributor reported a 4.4% reduction at depth 32, 1.2–1.9% reductions for heavy compute, and no render regression. GTA V B1 moved from 75.761 to 75.805 FPS, with reported IPI1 and IPI0 reductions of 4.8% and 12.1%. The contributor recorded zero GPU faults and zero kernel warnings.

The measurements cover the pre-rebase candidate. Exact-head runtime and teardown qualification remain open.
