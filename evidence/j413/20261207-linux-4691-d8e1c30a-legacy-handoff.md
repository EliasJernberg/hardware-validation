# J413 legacy Stage 2 handoff on Linux #4691

The [operator report](https://github.com/aurora-silicon/linux/pull/4691#issuecomment-7466953920)
identifies Linux PR head `d8e1c30afb1262506d8e777f30cb8cd91fc00969` on
J413 (T8112) with macOS 27.2.1 stub and Aura 1.0.0b20. The default kernel
command line booted with zero failed systemd units and zero kernel warnings.

The Stage 2 handoff exposed the legacy version and notch keys. The internal
display was enabled at 2560 × 1664, Borealis enumerated the M2 GPU, and the
ISP captured 10 of 10 1080p NV12 frames. Two 15-second deep-sleep cycles
using the PMU RTC both succeeded. Display, Vulkan enumeration and a second
10-frame ISP capture passed after resume.

Scope: this is the operator's legacy-key row. It does not cover the renamed
Stage 2 version key or the M3 leak-fuse fallback under review.
