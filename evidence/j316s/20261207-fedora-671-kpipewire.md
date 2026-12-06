# Fedora #671 KPipeWire H.264 on j316s

PR head: df6fee87ade6bcc0da7ade0748987e4ed78a2fd4.

VENC-ALL recorded an exact-head native build and run in the machine lane. TestEncoder recorded 14 passed, zero failed, six skipped. The three V4L2 M2M profile cases and the resize reinitialization case passed.

Independent playback verification decoded the archived 1920x1080 Main sample (60 frames) and the 641x481 Baseline input padded to 656x482 (30 frames) with FFmpeg -xerror. Both decoded without error.

Source: https://github.com/aurora-silicon/fedora-aurora/pull/671

Trace: traces/codec/20261207-venc-all/kpipewire-live-m1pro/. This is encoder-level evidence. Packaged KDE screencast evidence is tracked separately.

    063c10584f138eb42428b98635c7bd87ad1ae5573da23d6b9865bdcefc85479d  traces/codec/20261207-venc-all/kpipewire-live-m1pro/v4l2-1080p-main.mp4
    10898a254b3fa626722f7556895bd3414054fdfcd51c65a8af56c7fccf1477b2  traces/codec/20261207-venc-all/kpipewire-live-m1pro/v4l2-641x481-odd-base.mp4
