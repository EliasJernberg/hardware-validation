# libva v4l2 request 7 J613 live video

The [J613 report](https://github.com/aurora-silicon/libva-v4l2_request/pull/7#issuecomment-7460345462)
identifies libva-v4l2_request #7 head d50df4af2c625393251166cc99ecee72a157e47e.
Live AV1 10-bit, H.264 High 10, HEVC Main 10 and four 8-bit streams each
matched all 30 reference decode frames. H.264, HEVC Main and HEVC Main 10
encodes each produced 30 decodable frames. The H.264 encode logged ten
DART translation faults. The two HEVC encodes logged zero. Chrome AV1
and the native offline Meson suite remain outside this row.
