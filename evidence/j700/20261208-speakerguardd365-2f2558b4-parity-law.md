# Speakerguardd #365 source validation on J700

GX-ROWS reported a silent arm64 source test at `2f2558b46da2132b50c98957c35aa93b186286a7`. The shipped-attestation test failed because the recorded parity attestation did not match the changed implementation. The same test passed 1/1 on base `8e345d6a8750ca21df6051eda463b9330569a996` on the same machine. Four other suites passed 95/95, 8/8, 7/7 and 33/33.

This receipt records a source test failure. There was no speaker playback or reboot.

[Exact-head failure and base control](https://github.com/aurora-silicon/speakerguardd/pull/365#issuecomment-7498179003)
