# Linux #5124 J413 notch geometry prototype

MIC-HQ-AIRS booted J413 with the `f7516e660abd68baaf576d7bad6f107b53bc2495`
kernel and a prototype DTB adding the panel cutout. In the live
2560×1664 mode, the reported cutout was 310×58 at x=1125. With the
camera and main microphone active, the DCP recorded a matching
presentation of mask 0x3 and the kernel plane measured 324×65
at x=1118, y=0. A software replay with the measured geometry
produced the notch outline.

The captured desktop plane also showed the GNOME Shell preview.
The lab owner then disabled the preview helper for the J413 and J615
viewing sessions. This was a temporary viewing setup. The integrated
kernel and stock-icon handover still require their own test.

J413's built-in keyboard and trackpad were unavailable on this
prototype branch. The saved default was preserved.

[Kernel PR and integration context](https://github.com/aurora-silicon/linux/pull/5124)
