# Mesa #2058 live AGX3B Vulkan tests on J773g

The contributor ran the exact Mesa #2058 patch fb92fefa245c087e84b51167f8b4c2fc035e9c3e applied to aurora-wip dcb17a8d3cafb3c98f7d890131444c88a2fbbe50 on the J773g M4 Mac mini (G16G B0, AGX3B). The kernel was 7.3.0-j773g-w4248, the Vulkan driver was Borealis, and the shader cache was disabled.

Of the supported cases, all 1,620 passed with no failures, warnings, or kernel GPU faults. The reported groups additionally accounted for 482 unsupported cases. The exercise included SPIR-V phi instructions, subgroup operations, GLSL switch, compute pipelines, smoke, and basic renderpass draws.

The result covers the exact PR patch on the stated base. The contributor did not provide an overlay archive or binary digest.

[Contributor's exact-patch J773g result](https://github.com/aurora-silicon/mesa/pull/2058#issuecomment-7487968876)

## Landing source comparison

REVIEW8 reconstructed the reported J773g source tree from the stated base and patch. Its agx_spill.c blob cecada07aded87279d9c27cfeda3806740b71e9e matches the file in the landed merge 27bc0de4dd5f0d653c13b5f976aecdfd063beea2. Six other files differ between the reported test source and the landing due to intervening aurora-wip changes. The comparison verifies the spill compiler file's parity with the reported source combination.
