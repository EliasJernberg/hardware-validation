# Linux #4612 P010 implementation result on J616s

The implementation commit `43bb62e801cc1f58de64b05e102d1af65bd19b3d` reports J616s streaming P010 with the wider configuration-6 presets. Eight sizes, including 1080p and 720p, streamed 30 frames each. An additional 1080p run streamed 300 frames in 10.3 seconds with no reported firmware errors. The author reports that corresponding P010 and NV12 views matched within NV12 run-to-run variation.

This result is reported in the implementation commit. The PR head later moved to `d5d1d70208f899252e56b70531825a4d35295e4f`, which shares the presets across M4 Pro and Max boards. Final-head qualification and the other models are outside this receipt.

[Implementation receipt](https://github.com/aurora-silicon/linux/commit/43bb62e801cc1f58de64b05e102d1af65bd19b3d)
