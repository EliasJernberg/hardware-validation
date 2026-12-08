# ALARM #608 native aurora-diag 0.6.0 verification

GX-ROWS tested exact recipe head `4b6b04ccd14586c8c35c1348a2cf1a56f1bcd82e`
on J473 (M2, native ARM64). The pinned archive digest matched, the recipe
passed its shell syntax check, all 217 source tests passed, the staged
install succeeded, and live status returned valid JSON.

The separate J473 package trial ran the 0.6.0 package from a temporary
directory. The demo reported the camera and both microphones absent.
The JSON run exited 2 when no capture device was available. This covers
the packaged no-device behavior. Live indicator handover remains open.

[Native staged-install and status receipt](https://github.com/aurora-silicon/alarm-aurora/pull/608#issuecomment-7511831254)

[Packaged no-device receipt](https://github.com/aurora-silicon/alarm-aurora/pull/608#issuecomment-7511541693)
