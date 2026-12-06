# J613 Mesa #1955 viewport and scissor readback

The [J613 reporter](https://github.com/aurora-silicon/mesa/pull/1955#issuecomment-7462290782) verified exact Mesa head `ad7173599b60a335fd11d8746a347561c310ebdf` on T8122, G15G C0, with 16 KiB pages and the default kernel command line. The native `hk-cpu-upload-bench`, including the viewport/scissor correctness case, exited successfully.

The live Borealis overlay returned 16,384/16,384 expected pixels in each of eight workloads. The workloads covered standalone viewport and selector updates, combined scissor and vertex push constants, full-state fallback, render-pass invalidation, cull changes and alternating tiles. The reporter confirmed the fast path with debugger counts across 89 draws and repeated the checks under the Mesa verifier. The kernel log showed zero GPU or IOMMU faults.

The trial covers the reported J613 workloads. Multiple viewports and active depth bias were outside the trial. The [exact hosted build](https://github.com/aurora-silicon/mesa/actions/runs/47681599809/job/146183682155) separately failed two bind-tail validator tests.
