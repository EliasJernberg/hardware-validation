# libva-v4l2_request #7 VA-API encode on J700

The PR author tested 0697c1b093d714513208d84223cab278acb6f83f on a MacBook Neo (J700, T8140), Fedora 45 with the default EDGE 7.3.0-f5f6446c0265 kernel and libva 2.24.1. The native GCC build passed with warnings treated as errors, and all 19 targeted tests passed with real V4L2 devices present.

At 1920×1080 and 30 frames/s, H.264 High, HEVC Main and HEVC Main 10 from P010 each encoded and decoded 30/30 frames without decode errors or kernel warnings. PSNR was 40.56, 41.42 and 44.24 dB respectively. The H.264 stream also passed an AVD VA-API decode round trip.

[Native hardware result](https://github.com/aurora-silicon/libva-v4l2_request/pull/7#issuecomment-7472323189)
