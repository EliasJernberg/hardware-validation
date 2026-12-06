# J473 G14 GPU low-power cap

The contributor ran J473 (M2, firmware 27.2) on trial kernel
`1013e5aefe02226e1e50a1f57fd3d7ac8f1d5579`, with its DTB loaded
through Aura 1.0.0b19 Stage 2 candidate `d7585ae5`. The trial used
the default command line. PR head `880120442f3a` adds only host
harness changes on top of that kernel.

- Default inputs: three vkcube starts, 32 Vulkan soak cases and ten
  fresh clients completed without failures, timeouts or kernel errors.
  Power Saver selected the machine's 30 W package target. Its PHPC
  reading stayed at zero and the GPU ceiling stayed unchanged.
- Development trial: with a different power reading and a temporary
  lower target, the GPU ceiling moved from state 8 to state 1 and
  draw settled at 1.05–1.13 W. The ceiling returned to state 8 on
  Balanced. This measured the mechanism with development inputs.
- Restored the saved kernel `f5f6446c` and original Stage 2. The next
  entry was empty, SELinux was Enforcing, and zero units failed.

[Contributor's test report](https://github.com/aurora-silicon/linux/pull/4762)
and [development-trial measurements](https://github.com/aurora-silicon/linux/issues/4383#issuecomment-7453441499).
