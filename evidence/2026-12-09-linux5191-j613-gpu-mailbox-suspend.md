# Linux #5191 J613 GPU mailbox suspend

The contributor booted J613 with the kernel and matching DTBs containing exact PR commit `50da1f0f09bfc4b18765e64335f35313b2605f7b` on top of `d781b827`. The Stage 2 DT exposed the expected GPU mailbox sleep property. The reported awake mailbox interrupt count was unchanged at 240 per 20 seconds.

All three 60-second s2idle runs passed. Per-CPU s2idle exits fell from 112–128 per minute on the baseline to 2, 3 and 3 in the exact trial. All three deep-sleep cycles passed with RTC wake. The Vulkan benchmark passed before sleep and after each sleep mode. The report recorded zero bad dmesg lines.

The two-hour s2idle and energy measurement remain pending in the source thread. Independent readback verified that the landed merge includes the exact reviewed commit as second parent and the one changed GPU DT blob is identical. [Contributor evidence and long-test scope](https://github.com/aurora-silicon/linux/pull/5191#issuecomment-7527546927) · [Exact J613 measurements](https://github.com/aurora-silicon/linux/pull/5191) · [Landed merge](https://github.com/aurora-silicon/linux/commit/69fdc851495931430f883693de6552e0951de992)
