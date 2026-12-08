# Aurora Diag #36 live main microphone window on J616s

DIAG-MICSRC ran exact `7f228249c51c9120a57be806dbdbaa8edc4377fc` in the
J616s M4 Pro desktop session on saved edge kernel `669c36d9`. The
six-second privacy demo window opened with the main microphone enabled.
The array PCM had reached `RUNNING` at the first half-second sample and
remained active for six seconds. The window closed automatically with
exit 0. PipeWire then idled and closed the PCM.

This records the successful initial window activation. A later review
confirmed that a background lookup error can leave live capture controls
unable to retry. The regression is tracked separately.

[J616s live window receipt](https://github.com/aurora-silicon/aurora-diag/pull/36#issuecomment-7514644629)

[Background lookup retry failure](https://github.com/aurora-silicon/aurora-diag/issues/37)
