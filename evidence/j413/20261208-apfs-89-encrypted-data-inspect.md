# APFS #89 encrypted Data inspection on J413

UPGRADE-FLOW ran the arm64 aurora-stub at ea203250681967822c0f6614dded80edccd44d93 on a J413 M2 MacBook Air against an existing Linux-created stub. The read-only inspect command returned exit status 0, reported the Data volume as encrypted and emitted no bootability refusal. The test exercised inspection only.

[Contributor hardware report](https://github.com/aurora-silicon/apfs/pull/89#issuecomment-7483760050)
