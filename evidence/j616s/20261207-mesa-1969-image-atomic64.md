# J616s Mesa #1969 image atomic validation

The [draft PR report](https://github.com/aurora-silicon/mesa/pull/1969) records J616s M4 Pro (T6040), kernel `7.3.0-m4.251` and Mesa driver `90c656ee6`. G17P is the Mesa profile for this board when the kernel reports the AGX3 and HAL200 runtime. J616s is physically an M4 Pro.

The targeted Vulkan test passed five of five cases, with 4,032 exact texels and zero torn loads. The report records 1,496 image-atomic, 9,336 robustness and 326 sparse CTS passes with zero failures in those selections. Thirteen targeted vkd3d-proton checks moved from skipped to passing, and no GPU recoveries were reported.

The contributor describes `90c656ee6` as differing only in tests from draft head `2b8210f54d0705d6da2b733ead299892133e1bb6`. That tested driver commit could not be retrieved for byte comparison. This entry records the reported driver trial.
