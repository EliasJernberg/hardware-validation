# Linux #4255 Pascal memory clocks on J473

The contributor reports a J473 M2 Mac mini test with a GALAX GTX 1080 in an EG02 Thunderbolt enclosure, using the default kernel command line. The tested #4310 and #4255 heads have identical Git trees according to the contributor's comparison. The #4255 head is ce3a11c7d9eacfa824d726232d25588c81c2b8f1.

The memory clock rose from about 404 to 3337 MHz. All three warm boots passed. The 30-minute soak matched 38/38 VRAM hashes, held the target clock and reported zero runtime faults. The saved boot was restored.

[Contributor hardware report and tree comparison](https://github.com/aurora-silicon/linux/pull/4255#issuecomment-7469387554)
