# Fedora #706 J473 speaker graph mute measurement

The author tested the Fedora #706 filter-graph patch from `f4ba456bba4c3666a07e3e12f334421e5e993f6f` on a J473 M2 with PipeWire 1.6.11-1.fc45.aurora2. The candidate test combined the patched filter-graph module, the voicing plugin from speakerguardd #375, and a graph that delegates mute to its volume control. The comparison used three stock and three candidate runs.

The stock runs reported mute and unmute bursts between 2.2× and 38.2× the steady high-band level. The candidate runs reported 1.0× on both edges and exact digital zero during the one-second mute. The author restored the stock files and verified the installed packages afterwards. This result covers the combined graph and plugin configuration. The built Fedora RPM with the merged speakerguardd dependency still needs its lab run. [Author's native measurement](https://github.com/aurora-silicon/fedora-aurora/pull/706)

GX-ROWS also tested packaging at the same exact head on J316s (T6000, boot `3ac2f276`) and J713 (T8132, boot `af921e34`). Both silent native aarch64 runs verified the Patch1015 file and Patch1013–Patch1015 declarations, then passed all 78 spec tests without a reboot. [Native packaging receipt](https://github.com/aurora-silicon/fedora-aurora/pull/706#issuecomment-7534925578)
