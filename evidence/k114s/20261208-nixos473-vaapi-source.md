# NixOS #473 VA-API source regression on K114s

K114s (T6050) ran the scoped native AArch64 checks for NixOS PR head `fd4a2258878106266325f41972da339638187b5d`. The booted kernel was `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`.

Source inspection confirmed the removal of the legacy `asahi_drv_video.so` link and the presence of the build guard against it. The recipe retains `aurora_drv_video.so -> v4l2_request_drv_video.so`. The speaker-stack suite passed 76/76 and the session stayed silent.

The receipt covers source checks and native unit tests. A Nix package build, installed VA-API discovery, and native video decode are outside this run's scope.

[Contributor's K114s and J473 receipt](https://github.com/aurora-silicon/nixos-aurora/pull/473#issuecomment-7491807827)
