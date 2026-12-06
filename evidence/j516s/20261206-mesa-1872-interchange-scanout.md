# Mesa #1872 Interchange scanout on J516s

The contributor verified the Mesa `6dd4e79107e895a3926462f7f8c84fa5833b3895`
Gallium, EGL and GBM overlay in process mappings on J516s (M3 Pro, G15S
B1). The report does not identify the running kernel, aura build or
compositor.

- The internal display scanned out at 3456×2234 at 120 Hz. KMS plane 0
  reported the Interchange modifier for XR24 and AR30, with two
  distinct blend CRCs per format.
- A GLES sRGB FBO read back `(127,188,63,255)`. Vulkan Interchange
  round-trips passed all 196,608 pixels for each of four tested
  formats at 512×384.
- No new DCP, DART or GPU faults. Nine unit suites passed, including the
  new G15S shared-buffer case.

[J516s test report](https://github.com/aurora-silicon/mesa/pull/1872#issuecomment-7454447744)
