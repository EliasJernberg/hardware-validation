# J274 AVE encoder bring-up

The Linux #5057 contributor reports that a patched module bound on J274 and that live FFmpeg VA-API encoded 1080p H.264 CBR at 4 Mb/s (40.57 dB PSNR, no decode errors) and 1080p HEVC CQP 24 (49.16 dB PSNR). The report records no AVE or DART errors.

The PR head at collection was `c82420114b944bb7cc335c94f05e83b2e41e8fa1`. The hardware report identifies the module as patched but supplies no built-module revision, so exact-head hardware attribution remains open.

[Contributor report](https://github.com/aurora-silicon/linux/pull/5057)
