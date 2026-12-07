# Linux #5037 J873g dual-display boot

The contributor reports multiple clean J873g boots with HDMI and USB-C DisplayPort Alt Mode connected. Both displays reported 1920×1080 at 60 Hz with valid EDIDs. The PR identifies Aura #722 as the companion handoff change. The report provides no separate tested kernel build identifier.

The reported hardware exercise covers boot. A separate review replay showed the code still attempts display power-off on timeout while audio DMA is busy.

[Contributor report and review](https://github.com/aurora-silicon/linux/pull/5037)
