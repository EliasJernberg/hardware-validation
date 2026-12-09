# SpeakerGuard #375 silent DSP and session tests on J700 and J316s

The operator ran the native arm64 in-memory Rust DSP/C-ABI tests and Python session suite at `02827dd260be13a64667c9e6d0f716fbabfcc1d4`. No audio devices were opened. On both machines the voicing tests passed 8/8, spatial tests passed 2/2, the C-ABI tests passed 3/3, `gen.py --check` passed and the session suite reported 425 tests OK. The DSP test reported zero real-time allocations. Tainted evidence: no. [Exact-head silent result](https://github.com/aurora-silicon/speakerguardd/pull/375#issuecomment-7539399629)
