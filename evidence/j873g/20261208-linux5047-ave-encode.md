# Linux #5047 J873g hardware video encoding

The contributor reports J873g (T8152) results at the exact Linux head `fc3617b62db23aa519af0174aa51dccc32d1b051` with the macOS 27.2 stub. H.264 1080p30 CBR and HEVC 1080p30 CQP/VBR each produced 30 frames with zero decode errors, at 40.50, 45.60 and 29.61 dB PSNR respectively. A 720p30 H.264 test observed SPS/PPS repeated on successive IDRs. Chromium and Firefox completed H.264 WebRTC roundtrips. The report records zero AVE or DART errors and 80/80 AVE KUnit passes.

The reported tests cover H.264 and 8-bit HEVC encoding plus browser roundtrips. P010 HEVC, 4K encoding and T8152 MCTF remain open.

[Exact-head contributor result](https://github.com/aurora-silicon/linux/pull/5047)

## Replacement head attribution

The contributor updated the PR's Tested and Testing sections to attribute the same J873g H.264, HEVC, WebRTC and KUnit results to replacement head `aadad71eb916696a75f7c2a68df89462574711e0`. The updated text provides no separate boot or run identifier. The J773g replacement-head regression is recorded separately.

## Host fixture follow-up

Linux #5047 advanced to `352629b66dbebcffdbe9bc00f7fa682272be6d42`. The only changed file since `aadad71e` is a host test header, which adds a no-op logging stub. The recovery fixture passed under ASan and UBSan with the exact replacement sources. The J873g encode and J773g regression reports describe boots of `aadad71e`; the replacement has identical kernel source.

[Contributor follow-up](https://github.com/aurora-silicon/linux/pull/5047#issuecomment-7492712227)
