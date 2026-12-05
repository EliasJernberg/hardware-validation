# J773g Mesa synchronization resolver

An independent tester loaded warm AArch64 ICDs built from Mesa #1714 at exact
`ab17140e314bcc50f3fde64a9deb3d9ec0455a69` and its parent `f59282c04a1c`
on the same J773g M4 saved kernel. Both builds passed 634 of 635 selected
Vulkan CTS cases with the same unsupported shaderFloat64 case and zero
failures. GPUBench draw and compute matched their CPU oracles in both arms,
with 12 of 12 CRC checks passing at depths 1, 4 and 16. The report lists zero
kernel faults or failed units and verifies the saved boot and ICD afterward.

[Independent J773g A/B report](https://github.com/aurora-silicon/mesa/pull/1714#issuecomment-7438959801)
