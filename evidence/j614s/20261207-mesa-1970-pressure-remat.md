# Mesa #1970 pressure rematerialization on J614s

- Revision: `b0eebaf934c07b8eb5b9331910265193f980820b`.
- Target: J614s, M4 Pro, G16S B1, Linux 7.3.0-9-1-ARCH.
- Result: The reporter observed both new pressure rematerialization unit tests pass. The full Asahi suite built with the DRM shim reported 329 passes, three skips and zero failures.
- Scope: Native host compilation, compiler fixtures and DRM shim execution. The report contains no physical GPU shader readback.
- Source: https://github.com/aurora-silicon/mesa/pull/1970
