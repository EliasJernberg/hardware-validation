# Linux #5295 capture privacy v2: mode 0, panel_off=continue, nomodeset

The contributor booted fleet-config kernels of
https://github.com/aurora-silicon/linux/pull/5295 once each with an extra
kernel argument on the one-shot trial entry only (J615, kit `abf4ddc6`; J700,
kit `cbd3c0b7`). Each Mac returned to its saved default afterwards,
byte-identical.

- `capture_privacy.mode=0` (J615): every capture device reads "none",
  captures run without the indicator (no present events), turning the panel
  off revokes nothing, the kernel is not tainted by it, and raising the mode
  at runtime works while lowering it fails. The run found that the wired
  microphones had no ownership files in this mode; the head `cbd3c0b7` fixes
  that, and on J700 both microphones then read "none" at mode 0 and "kernel"
  after a runtime raise to 1, after which the full gated row passes.
- `capture_privacy.panel_off=continue` (J615): gated as usual; a stream keeps
  running while the panel is dark, a new one opened while dark is refused (no
  lit display), and the setting can be raised to revoke at runtime but not
  lowered back.
- `nomodeset` (J615): no display driver; captures are admitted without the
  indicator, counted in `uncovered`, never revoked, and logged; the camera
  reads "none".

No camera frames or microphone samples were kept.

[Draft pull request](https://github.com/aurora-silicon/linux/pull/5295)
