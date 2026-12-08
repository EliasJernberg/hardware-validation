# Linux #5124 J615 notch geometry prototype

MIC-HQ-AIRS booted J615 with the `f7516e660abd68baaf576d7bad6f107b53bc2495`
kernel and a prototype DTB that added the missing panel cutout. The live
2880×1864 mode reported a 308×55 cutout at x=1286. With the camera and
main microphone active, DCP recorded mask 0x3 and the kernel overlay
plane measured 322×62 at x=1279, y=0. A software replay with the same
geometry produced an outline around the notch.

A separate visual check on this trial showed a double outline while
the GNOME Shell preview was active. The trial establishes the kernel
plane geometry. Single-renderer presentation and the integrated PR
head require their own evidence. The trial remained held for viewing
with the saved default preserved.

[Kernel PR and integration context](https://github.com/aurora-silicon/linux/pull/5124)
