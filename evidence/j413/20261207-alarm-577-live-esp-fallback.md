# J413 ALARM ESP fallback verification

The [J413 report](https://github.com/aurora-silicon/alarm-aurora/pull/577#issuecomment-7460605060)
identifies ALARM #577 head 15f7d6b0095198b00dd2acac96f1441d55e8fb64
on Linux 7.3.0. Native arm64 unittest reported 1,048 tests with three
skips and zero failures. The vendor firmware loader passed bash syntax
validation. Read-only live checks on the legacy chosen-property path
resolved the mounted ESP in the Mesa calibration and Touch ID readers.
The vendor firmware reader selected the legacy property and obtained
the matching ESP partition UUID.
