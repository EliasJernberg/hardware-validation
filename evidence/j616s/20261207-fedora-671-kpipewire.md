# Fedora #671 KPipeWire H.264 on j616s

PR head: df6fee87ade6bcc0da7ade0748987e4ed78a2fd4.

VENC-ALL recorded an exact-head native build and run in the machine lane. TestEncoder recorded 14 passed, zero failed, six skipped. The three V4L2 M2M profile cases and the resize reinitialization case passed.

Independent playback verification decoded the archived 1920x1080 Main sample (60 frames) and the 641x481 Baseline input padded to 656x482 (30 frames) with FFmpeg -xerror. Both decoded without error.

Source: https://github.com/aurora-silicon/fedora-aurora/pull/671

Trace: traces/codec/20261207-venc-all/kpipewire-live-j616s/. This is encoder-level evidence. Packaged KDE screencast evidence is tracked separately.

    edaba70f4fb595ad5c04ab5ae3ffa2fb16896c64136751eaebf774f8e7846565  traces/codec/20261207-venc-all/kpipewire-live-j616s/v4l2-1080p-main.mp4
    d944f90efc735b6a8652f1085f036de57aea2ceda2649196c27ddc83ee9f214a  traces/codec/20261207-venc-all/kpipewire-live-j616s/v4l2-641x481-odd-base.mp4
