# Linux #4654 AVE bind and preservation on J773g

J773g booted exact `9f46d064f99e7cf6474244bc7066d6b6c8a355fc`. The AVE encoder and DMA modules bound, and V4L2 reported H.264/HEVC capture and NV12/P010 input formats. Graphics stress passed 8/8, external display survived deep sleep, and the contributor restored stock. This run did not encode video.

[Exact bind and preservation result](https://github.com/aurora-silicon/linux/pull/4654#issuecomment-7450484982)
