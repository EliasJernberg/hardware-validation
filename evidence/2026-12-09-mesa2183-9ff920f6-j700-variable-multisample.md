# Mesa #2183 J700 variable multisample rate

The contributor tested exact `9ff920f60605e381865b01b00f8ff7270467c2d6` on J700 (T8140, G17P B1). The 1-, 2-, and 4-sample variable-rate Vulkan CTS matrix passed 462/462 across seven pipeline and shader-object modes. The broader unfiltered monolithic group had 66 passes, 900 unsupported cases, and zero failures. The contributor also reports 286/286 Asahi host tests and zero GPU errors in dmesg. The row covers J700. [Exact native receipt in PR](https://github.com/aurora-silicon/mesa/pull/2183)
