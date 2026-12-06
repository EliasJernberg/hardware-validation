# Aura #483 Stage 2 display on j473

Contributor-reported live test at 156b483002c10c8575919ff985fad7892f4f44ca using Stage 2 artifact 16010334033 from CI run 47702678988. The contributor reports restoring the production default and clearing the one-shot marker.

Matched HDMI A1/B/A2 on the same sink, kernel and cmdline. Stage 2 modeset was 3249/1942/3249 ms, a 1307 ms reduction. Linux DRM and handoff matched.

The reviewed replacement d3c3aefa8db9b4c8402b33f5b916f01a43174aa8 changes only the host test relative to the tested head. These are Stage 2 receipts.

[Contributor report](https://github.com/aurora-silicon/aura/pull/483#issuecomment-7467229079)
