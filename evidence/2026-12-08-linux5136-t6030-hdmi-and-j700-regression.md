# Linux #5136 T6030 fixed HDMI and J700 regression coverage

Two hardware reports name exact
`8dbe83416ad3e419d3ab09ead8f4c3ce260c91f5`.

On J516s (T6030, M3 Pro, firmware 27.2), fixed HDMI with a Dell S2725QC
ran at 3840×2160 at 120 Hz with DSC and HDMI audio. Two distinct deep
sleep cycles resumed the display and audio automatically, without
manually toggling display power. The measured refresh rates were
120.00 Hz before sleep and 120.00 Hz and 120.03 Hz after the two wakes.
The tester reported no swallowed display swaps or kernel warnings.
The native ATC DP, mux, and DCP AV service tests also passed, including
53 of 53 AV service identity admission cases.

On J700 (T8140, A18 Pro, firmware 26.6.2), all 48 native DCP and ATC
KUnit suites passed. One s2idle cycle and one deep sleep cycle restored
the internal 2408×1506 panel, backlight and Wi-Fi, with two recorded
suspend successes and zero failures. The external DisplayPort connector
was disconnected during this run. The fixed HDMI measurement above
applies to J516s.

[J516s fixed HDMI, audio and deep sleep](https://github.com/aurora-silicon/linux/pull/5136#issuecomment-7513947128)

[J700 native DCP and sleep regression checks](https://github.com/aurora-silicon/linux/pull/5136#issuecomment-7514118052)
