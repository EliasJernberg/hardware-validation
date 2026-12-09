# SpeakerGuard #376 K114s silent verification with Fedora 44 binaries

K114s ran all 20 test binaries built for Fedora 44 from exact `55fd610971deb4d4a08a72cbfe0c47ec043b6d71`. There were 242 passes. Three CLI tests could not find the build-tree executable on the target and passed in hosted x86 and ARM CI. On the target's own installed AID49 bundle, the compiler-gap and macOS parity checks passed with the candidate parity file. The older installed parity file correctly refused the law mismatch.

No audio was played, no packages were installed, and the machine required no reboot. SELinux remained Enforcing with no new kernel messages, zero failed units and the staged files removed. This completes the silent follow-up to the earlier partial run. [Native result](https://github.com/aurora-silicon/speakerguardd/pull/376#issuecomment-7537194224)
