# Linux #5124 microphone gate and J413 control

The tested kernel and modules were built from `0862a037`. The
`8b282eb9953b04f3b9d1c069c7bacc76ae511c40` kit changes only device trees,
and J616s, J700 and K114s use byte-identical DTBs in both kits. The
three guarded one-shot trials restored their saved boots.

| Machine | Main microphone present → first read | Low-power present → first read |
| --- | ---: | ---: |
| J616s (M4 Pro) | 4.990 → 20.402 ms | 7.002 → 276.258 ms |
| J700 (A18 Pro) | 12.262 → 28.746 ms | 11.269 → 287.731 ms |
| K114s (M5 Pro) | 5.278 → 23.102 ms | — |

All measured paths refused capture with the panel off. The J616s
combined mask was `0x6`, and five subsequent array openings each
waited for admission. All three main microphone paths waited for a
fresh indicator present after s2idle. J616s reported no oopses or DART
faults. The trial Touch ID service failure also occurred on the main
kernel and is tracked in Linux #5145.

A separate J413 comparison is a negative result for the earlier
`29f6e805` series kit. It lost the built-in keyboard, trackpad and ANE
after an MTP firmware crash. The `feebf517` main nightly control with
the same saved Stage 2 retained all three. This comparison does not
isolate the kernel image from the trial DTB, and the current head needs
its own J413 result. The owners retain the merge hold for this issue.

[J616s hardware receipt](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7516006782)

[Older J413 observation](https://github.com/aurora-silicon/linux/pull/5124#issuecomment-7511608848)

[J413 baseline kernel build](https://github.com/aurora-silicon/linux/actions/runs/48015261461)

[Main-kernel Touch ID issue](https://github.com/aurora-silicon/linux/issues/5145)

The follow-up boot kept the `29f6e805` kernel and staged the canonical
`feebf517` J413 DTB in both J413 slots. The MTP crash and the loss of
keyboard, trackpad and ANE recurred. The known-good main nightly also
packages a separate firmware-specific J413 DTB, so the staged files do
not establish byte identity of the live trees. A clean build of the
current microphone head is pending.

[Clean current-head kernel build](https://github.com/aurora-silicon/cloud-build/actions/runs/48054081356)
