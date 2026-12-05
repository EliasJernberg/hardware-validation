# J473 HDMI regression on Linux #4507

TEST-ROWS-A reported a dark HDMI display on J473 (T8112, firmware 27.2) with the exact signed 9be14ecafcc72d65f863934d519871b3ae4bd7a7 candidate. The saved 1675a623 Edge baseline scanned out XR30 on the same Mac and display. On the candidate, fbdev rejected XR24 and did not create fb0. The connected HDMI output stayed disabled and had no active plane after more than four minutes in GNOME Wayland. The saved system was restored and HDMI scanout returned.

[Native A/B receipt](https://github.com/aurora-silicon/linux/pull/4507#issuecomment-7439428819) · [Signed build](https://github.com/aurora-silicon/cloud-build/actions/runs/47517529560/artifacts/15936356426)
