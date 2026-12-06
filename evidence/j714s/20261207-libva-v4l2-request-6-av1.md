# J714s 8K AV1 decode with libva-v4l2_request #6

The [author](https://github.com/aurora-silicon/libva-v4l2_request/pull/6)
reports three 570-frame runs at 106.74 fps with the AX03 opt-in on
J714s M5 Pro, libva-v4l2_request `e496e7d` and Linux #3978
`7c328119`. With the opt-in unset, linear P010 matched libdav1d
MD5 for all 570 frames. The AX03 run measured completion and
throughput. The comparison against libdav1d applies to linear P010.
The current PR head `d4ee3cac` is a subsequent merge.
