# Mesa #2057 live AGX3B Vulkan tests on J773g

The contributor tested Mesa #2057 patch df9dd921e036c917f845183bf95d9677d9551be2 applied to aurora-wip a9b2e962132144f1493a176d260119791342393e on a J773g Mac mini M4 (G16G B0, AGX3B), with kernel 7.3.0-j773g-w4248 and the shader cache disabled.

All 1,620 supported Vulkan cases passed. The reported groups also accounted for 482 unsupported cases. There were no failures, warnings or kernel GPU faults. Tested groups include SPIR-V phi instructions, subgroup operations, GLSL switch, compute pipelines, smoke and renderpass draws.

The result applies to the stated patch and base. The subsequent f37245e883a58ef81c6fd29300acdb5c6b583037 head includes the landed Mesa #2058 compiler changes.

[Contributor's exact-patch J773g result](https://github.com/aurora-silicon/mesa/pull/2057#issuecomment-7488075019)
