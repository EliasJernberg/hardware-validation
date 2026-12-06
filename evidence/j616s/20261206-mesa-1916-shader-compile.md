# J616s Mesa #1916 shader compilation and GLES checks

The contributor reports native J616s M4 Pro (G17P) results on kernel
`7.3.0-m4.251` with [Mesa #1916](https://github.com/aurora-silicon/mesa/pull/1916)
at `9f22ece74678592686a25f1331d10c6c81916ef8`, compared with
`aurora-wip` `e0795b04a`. The Aura version was unspecified.

- Five large compute shaders produced byte-identical binaries and
  matching shader statistics. Reported compile time fell 2.2–3.8%.
  The author notes that three of the five gains are close to run-to-run
  variation. The Vulkan workload compiled pipelines without submitting them.
- GLES3 passed 392/392 and the texture probe passed 3/3. The report
  records zero GPU recoveries.
- Separate DRM-shim replay matched compute and vertex shader statistics.
  The Asahi and compiler/NIR test suites passed 451/451.
