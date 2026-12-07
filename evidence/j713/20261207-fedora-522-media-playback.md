# Fedora #522 media playback on j713

The contributor reports exact-head hardware verification at 86c2debafad0e6566c6d42e1a475bbfd70e00e44 using Fedora 45 artifacts from CI run 47703416717. The RPM payloads ran from an isolated staging directory on the saved default kernel.

On J713, Firefox played 4K H.264 High, HEVC Main 10 and VP9 Profile 2 using the staged libavcodec and the Apple video decode path. mpv used VA-API for all three clips.

The contributor reports no package installation or reboot and identical pre/post state.

[Exact-head contributor report](https://github.com/aurora-silicon/fedora-aurora/pull/522#issuecomment-7467550049)
