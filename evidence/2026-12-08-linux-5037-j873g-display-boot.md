# Linux #5037 J873g dual-display boot

The contributor reports multiple clean J873g boots with HDMI and USB-C DisplayPort Alt Mode connected. Both displays reported 1920×1080 at 60 Hz with valid EDIDs. The PR identifies Aura #722 as the companion handoff change. The report provides no separate tested kernel build identifier.

The reported hardware exercise covers boot. A separate review replay showed the code still attempts display power-off on timeout while audio DMA is busy.

[Contributor report and review](https://github.com/aurora-silicon/linux/pull/5037)

## Replacement head d6ba2968

The contributor subsequently reported a dual-display reboot pass at exact Linux head `d6ba296875345627214df9b79b6139f20f24835e`. HDMI and USB-C DisplayPort Alt Mode both reached 1920×1080 at 60 Hz with valid EDIDs. The contributor observed zero external aborts. The separate reviewer host replay confirmed that a busy device at the 500 ms deadline returns `-EBUSY` and that the guarded power-off calls require a successful wait. The hardware report covers reboot and display bring-up.

[Replacement-head review](https://github.com/aurora-silicon/linux/pull/5037#pullrequestreview-6224697065)
