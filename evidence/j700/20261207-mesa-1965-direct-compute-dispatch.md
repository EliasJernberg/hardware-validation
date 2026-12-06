# J700 Mesa #1965 direct compute dispatch validation

The [contributor](https://github.com/aurora-silicon/mesa/pull/1965#issuecomment-7463215976) reports a pass at exact Mesa head `acaeeeea22bde732146f6216b2ab2467f8985e13` on MacBook Neo J700 (A18 Pro, G17P B1, aarch64, kernel `7.3.0-7-1-ARCH`).

The launch-cache and scalar-chase tests passed, including direct-dispatch and proven-root cases. The Asahi suite passed 268 of 268 tests and the CPU upload benchmark passed. Live Vulkan verification passed cross-queue, clear-pass/load, and all five direct-compute-dispatch readback cases. The live results cover G17P.
