# J473 HDMI test on Linux #4507

TEST-ROWS-A reported a dark HDMI display in the late snapshot on J473 (T8112, firmware 27.2) with exact signed candidate 9be14ecafcc72d65f863934d519871b3ae4bd7a7. The saved 1675a623 Edge baseline scanned out XR30 on the same Mac and display. The candidate emitted XR24 fbdev warnings.

The retained candidate journal shows a displayed swap, color console takeover, and appledrmfb registration at 14:09:55 UTC. At 14:10:42 UTC, the night-mode service set compositor power-save mode to 3 and DCP powered off. The late disabled-output snapshot followed that power-off. A matched awake saved/candidate comparison is pending. The saved system was restored and HDMI scanout returned.

[Initial native receipt](https://github.com/aurora-silicon/linux/pull/4507#issuecomment-7439428819) · [Journal timing correction](https://github.com/aurora-silicon/linux/pull/4507#issuecomment-7439485221) · [Signed build](https://github.com/aurora-silicon/cloud-build/actions/runs/47517529560/artifacts/15936356426)
