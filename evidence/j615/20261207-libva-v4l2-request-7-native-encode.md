# libva-v4l2_request #7 VA-API encode on J615

The PR author tested 0697c1b093d714513208d84223cab278acb6f83f on a 15-inch MacBook Air M3 (J615, T8122), Fedora 45 with the default EDGE 7.3.0-f5f6446c0265 kernel and libva 2.24.1.

At 1920×1080 and 30 frames/s, H.264 High, HEVC Main and HEVC Main 10 from P010 each encoded and decoded 30/30 frames without decode errors or kernel warnings. PSNR was 40.64, 41.44 and 44.30 dB respectively.

[Native hardware result](https://github.com/aurora-silicon/libva-v4l2_request/pull/7#issuecomment-7472323189)
