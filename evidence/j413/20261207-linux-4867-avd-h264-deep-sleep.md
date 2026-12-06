# Linux #4867 H.264 decode and deep sleep on J413

The maintainer reports a J413 (T8112, M2) run on a tree identified as `0f4463338b0d` with Linux #4867 head `f43b534064fc59b673f01c6ef65664c8e6a67817`. The test used 27.2 firmware, 16 KiB pages, the default kernel command line and the 15-frame AVD queue. The combined source tree was unavailable through GitHub for independent blob comparison.

Hardware H.264 checksums matched software decode for all 60 open-GOP frames at each checkpoint before sleep, with a second context active, immediately after recovery, and after two 15-second deep sleeps. All 45 multi-slice frames matched at each reported checkpoint. HEVC and VP9 remained bit-exact at 60/60 and 30/30 frames before and after sleep. The maintainer measured 6.4 ms for decoder recovery after the deliberately damaged stream. Valid decodes produced zero AVD or DART errors. Both PMU RTC sleeps resumed with all eight CPUs online, no failed units, and zero warnings or sanitizer reports.

[Maintainer test report](https://github.com/aurora-silicon/linux/pull/4867#issuecomment-7460226125)
