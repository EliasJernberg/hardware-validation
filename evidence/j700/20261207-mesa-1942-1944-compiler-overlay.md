# J700 Mesa #1942–#1944 compiler overlay

The maintainer reports zero-reboot testing on J700 (G17P B1, AGX3B) with stock kernel `7.3.0-41.fc44.aurora.aarch64` and Mesa overlay `c687ae26c17e`. The overlay included #1942 `3ee35905b8c8`, #1943 `b9d262ad8a56` and #1944 `2491a6c164d0` over `d5b0c04b89f6`. The tester recorded the loaded library hashes and reported verification of touched blobs, including a clean merge of the shared #1943/#1944 packer.

- `agx_tests` passed 2,234 executed cases with one skip. This included #1943 terminal MRT tests and #1944's distinct-register bittest wait case. The #1942 aligned unsigned-add saturation test also passed.
- Vulkan CTS passed all 318 executed cases with 45 unsupported, including 60 monolithic MRT cases. GLES3 CTS passed all 230 executed cases. The tester reported zero GPU faults and driver warnings.
- The stock kernel did not advertise soft faults. The live #1942 coverage exercised the non-soft-fault path. The AArch64 unit test covered the new lowering.
- The #1943 live MRT result covers the combined overlay. The #1944 bittest evidence covers distinct inputs and leaves the [split-half wait finding](https://github.com/aurora-silicon/mesa/pull/1944#pullrequestreview-6211356730) open.

The combined source commit was unavailable from the upstream API at board update. Blob and runtime identity are attributed to the maintainer's report. [Mesa #1942](https://github.com/aurora-silicon/mesa/pull/1942#issuecomment-7459575778) · [Mesa #1943](https://github.com/aurora-silicon/mesa/pull/1943#issuecomment-7459576026) · [Mesa #1944](https://github.com/aurora-silicon/mesa/pull/1944#issuecomment-7459576270)
