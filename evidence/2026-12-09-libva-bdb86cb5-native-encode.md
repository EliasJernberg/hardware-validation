# Native VA-API encode and decode at the shared AVD source pin

The Fedora, ALARM, Debian and NixOS packaging PRs pin `aurora-silicon/libva-v4l2_request` to `bdb86cb5abba9a93e19f2be18f0d92d3bf1773b0`. The native Fedora 45 aarch64 driver was built directly from that source with zero carried patches. The tested driver SHA-256 was `5c124d5658e1174d290cc8e6ef5fc116062aea4eb0accd60c2caaef1213b3e49`. Native encode used driver auto-discovery and software decode checked the resulting bitstreams. Each reported encoding produced 60/60 frames with zero decode errors and no new kernel faults. Tainted evidence: no.

| Mac | SoC | H.264 PSNR | HEVC Main PSNR | HEVC Main10 PSNR |
| --- | --- | --- | --- | --- |
| J316s, MacBook Pro M1 Pro | T6000 | 45.34 dB | 40.44 dB | Unreported |
| J713, MacBook Air M4 | T8132 | 45.39 dB | 46.23 dB | 47.90 dB |

| Packaging PR | Head referencing the shared source |
| --- | --- |
| [Fedora #701](https://github.com/aurora-silicon/fedora-aurora/pull/701) | `0248231bc50d9d13f910a7badd0675388346e850` |
| [ALARM #617](https://github.com/aurora-silicon/alarm-aurora/pull/617) | `ac260c98d5d43c20814c7946b80ec7870b0e7f05` |
| [Debian #77](https://github.com/aurora-silicon/debian-aurora/pull/77) | `7344aab8875a694827182f4a60d5faa87fb64f27` |
| [NixOS #480](https://github.com/aurora-silicon/nixos-aurora/pull/480) | `c4c51c94e08469fa94550ad1411ac53cf66f8480` |

The hardware result applies to the shared source build. Each distribution's package build has its own CI checks.

## J413 High 10 decode peer

J413 ran the unchanged `bdb86cb5` driver with the authenticated Fedora FFmpeg release on its saved Linux system. The candidate matched 12/12 reference frame hashes for H.264 High and 12/12 for High 10. The published driver matched 12/12 for High and emitted zero High 10 frames. The candidate reported hardware AVD decoding and zero scoped media kernel events. Saved boot and package state matched before and after. This is a shared-source decode test.

## J473 replay of the exact Fedora 45 RPM

J473 ran the driver from Fedora #701 artifact `16204250362` in isolation on its saved Linux `669c36d9743b` boot. H.264 High selected AVD NV12 and High 10 selected AVD P010. Each returned 12/12 frame hashes matching both software and the earlier source-build reference. The released r11-3 driver matched all 12 High frames and returned zero High 10 frames. The candidate produced zero scoped kernel faults, and the installed RPM database and saved boot stayed unchanged. [Code-owner receipt](https://github.com/aurora-silicon/fedora-aurora/pull/701#issuecomment-7528474427) · [Candidate build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/48098473323/job/147650081635)

## J473 exact F45 RPM encode

With the same isolated Fedora #701 artifact, J473 used Apple AVE for 4K H.264 High, HEVC Main and HEVC Main 10. Each produced 12/12 decodable frames. Mean PSNR was 38.116, 38.934 and 40.067 dB respectively. The published r11-3 driver exposed no encoding entry point for those profiles and produced zero frames. The candidate emitted zero scoped faults and left the installed package database and saved boot unchanged. [Exact RPM build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/48098473323/job/147650081635)

## J473 Main 10 reconstruction parity

Fedora #701 artifact `16204250362` and the signed FFmpeg stack encoded the sealed 1080p and 4K P010 fixtures at 4 Mbit/s with no B frames. Apple AVE handled both sessions. Software decoding reproduced all 12 frame hashes at each size from both the archived same-Mac macOS 27.2 VideoToolbox and Linux V4L2 reference outputs. Each candidate bitstream had one I frame and eleven P frames. No scoped faults were observed, and the installed driver and saved boot stayed unchanged. [Exact F45 RPM build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/48098473323/job/147650081635)

## J473 NV12 reconstruction comparison

Using the exact Fedora #701 F45 artifact `16204250362` and published FFmpeg, J473 used Apple AVE to encode H.264 High and HEVC Main at 1080p and 4K. All 24 recovered NV12 input frame digests matched the original fixture digests. The four outputs each had one I frame, eleven P frames and zero B frames at the requested 4 Mbit/s.

H.264 High matched 24/24 decoded frame hashes from the archived same-Mac macOS 27.2 VideoToolbox output. HEVC Main matched 3/24, with the first differing zero-based pictures at 1 (1080p) and 2 (4K). Both codecs matched all 48 earlier Linux V4L2 decoded frame hashes. This reproduces the HEVC Main parity difference through two Linux application interfaces. The scoped kernel fault count was zero and the saved boot and RPM database were unchanged. [Exact F45 RPM build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/48098473323/job/147650081635)

## J413 NV12 hardware peer

J413 on the same saved Edge kernel and 27.2 firmware ran the same Fedora #701 F45 RPM and the same inputs. The ordinary-user attempt produced no streams because its display session was at the GDM greeter and the greeter held the media-device ACLs. A privileged diagnostic selected Apple AVE and produced four byte-identical MP4s to J473, with all 48 packet digests and all 48 decoded frame digests matching. This reproduces the 24/24 H.264 High and 3/24 HEVC Main comparisons against the archived J473 macOS reference. The diagnostic left permissions, installed package state and saved boot unchanged, with zero scoped faults. [Exact F45 RPM build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/48098473323/job/147650081635)

## J473 VA-API decode profile matrix

The published Fedora 45 r11-3 driver and exact Fedora #701 F45 artifact `16204250362` each used Apple AVD and matched 72/72 software frame hashes. The six profiles were H.264 Constrained Baseline and Main, HEVC Main and Main 10, and VP9 Profile 0 and 2. The decoded surfaces were NV12 or P010. Neither VA driver produced hardware frames for the separate H.264 and HEVC 10-bit 4:2:2 fixtures. For those fixtures the existing signed GStreamer P210 results still matched all 24 reference frames. The VA result is scoped to the tested driver and FFmpeg integration. No scoped faults were recorded, the package database stayed unchanged, and saved J473 was verified before release. [Exact F45 RPM build](https://github.com/aurora-silicon/fedora-aurora/actions/runs/48098473323/job/147650081635)
