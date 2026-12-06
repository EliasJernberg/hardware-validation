# J413 mutable SSBO descriptor verification

The [J413 report](https://github.com/aurora-silicon/mesa/pull/1920#issuecomment-7461337094)
identifies Mesa #1920 head 4677c8d03da278234fe66b5d9ad37ec3740a3936.
The arm64 Asahi suite passed 265 tests with two skips. The live Vulkan
non-sparse mutable SSBO control matched all 1,024 elements in each
of 50 dispatches. The report recorded no new GPU faults or MMU errors.
