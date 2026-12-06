# Mesa #1961 internal scratch on J516s

- Revision: `d351e75b857b1696b4600aa5036cfe417312b0f7`, Mesa overlay on stock kernel `7.3.0-f3822`.
- Target: J516s, M3 Pro, T6030, G15S B1.
- Result: The reporter observed 32/32 scratch tests pass, including all 16 new internal scratch cases. Vulkan CTS passed 394/394 across temporary arrays, unnamed array parameters, SPIR-V operand arrays and indexed draws, with no GPU faults or kernel log errors.
- Full-suite scope: 454 passes, three skips and two M5 software-transform feedback cases that also fail on the comparison parent. The live CTS row covers this G15S overlay.
- Source: https://github.com/aurora-silicon/mesa/pull/1961#issuecomment-7463293525
