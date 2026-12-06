# Mesa #1944 split-half wait on J613

The maintainer reports a zero-reboot overlay at Mesa head `f63ad688c24167e67a2bbc54368580f92635f063` on J613 (T8122, M3 G15G C0), with kernel `7.3.0-1-56.202612052251-ARCH`. Runtime loader logs identify the exact Mesa build.

The two bittest regressions ran among 39/39 targeted AArch64 compiler checks. The full suite reported 2,231 passes, one skip and zero failures. A Vulkan compute shader using shared compiler code returned 16,384/16,384 bit-exact words across 4,096 invocations, with zero reported GPU faults or kernel errors. The live GPU covers the shared AGX3 compiler path. The compiler tests cover the AGX3B-specific instruction encoding and the narrow split-half carrier.

[Maintainer test report](https://github.com/aurora-silicon/mesa/pull/1944#issuecomment-7460544934)
