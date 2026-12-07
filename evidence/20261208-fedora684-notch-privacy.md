# Fedora #684 privacy indicator fullscreen validation

The Fedora #684 author reports that the original Fedora 45 package reproduced a missing indicator on J713. The revised Shell resource passed all eight live camera and microphone indicator states over an active fullscreen surface at the preferred 2560×1664 mode. The author restored the original verified package pair and saved boot. The PR head at collection was `d8df33464df5f5eef312757d1d06499550f61706`; the J713 report does not supply a built package source revision.

A separate K114s run at `33b1ff09f0057f1778f49814c10c78a0e401ca96` verified the installed Fedora 44 package pair in shown and cropped fullscreen modes. That result applies to the earlier revision.

[J713 report](https://github.com/aurora-silicon/fedora-aurora/pull/684) · [K114s report](https://github.com/aurora-silicon/fedora-aurora/pull/684#issuecomment-7494047061)
