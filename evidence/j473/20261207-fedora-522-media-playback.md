# Fedora #522 media playback on j473

The contributor reports exact-head hardware verification at 86c2debafad0e6566c6d42e1a475bbfd70e00e44 using Fedora 45 artifacts from CI run 47703416717. The RPM payloads ran from an isolated staging directory on the saved default kernel.

On J473, isolated mpv used VA-API copy for all three 4K clips. The Firefox companion used an attached Thunderbolt GPU, so this row does not qualify Firefox on the integrated path.

The contributor reports no package installation or reboot and identical pre/post state.

[Exact-head contributor report](https://github.com/aurora-silicon/fedora-aurora/pull/522#issuecomment-7467550049)
