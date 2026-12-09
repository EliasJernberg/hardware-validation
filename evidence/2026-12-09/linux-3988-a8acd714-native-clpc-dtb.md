# Linux #3988 native CLPC host tests and DTB comparison

At Linux `a8acd714172e9f3946696ed71372468221042ce6`, native arm64 J700 and J316s passed the GPU demand, cleanup, GPU retrieval and ANE CPU OPP suites. The ANE suite passed all six cases, including five mutation controls. Tainted evidence: no. [Exact-head evidence](https://github.com/aurora-silicon/linux/pull/3988#issuecomment-7538901130)

Native DTC 1.8.1 on J473 and J316s produced byte-identical DTBs. The J604 DTB (`15323d1194419756e4c3fd29db6c02324de4343175d7027249ef00f10dc7939d`) added the expected CLPC frequency and SMC power fields and retained the cutout include. The J713 control DTB (`99b99187ff340c862bd6810f840ec4f18de2d5dfffaf183d7567880066259bfd`) was unchanged from the base. The J604 owner retains the live thermal, power and performance-profile matrix.
