# Aurora Steam Native #40 Wine ntdll performance on J616c

- PR revision carrying the tested patches: `43d10d46494d5c14693aa0e68a046952f9009b62`.
- Build: GE-Proton11-16-aarch64, prepared Wine tree from `proton-ge-custom@49fb9cb2826e` with all seven patches; the author reports byte-for-byte agreement with the source used for testing.
- Target: J616c Apple M4 Max.
- Reported results: standalone verification passed with zero failures in repeated runs. QPC improved from 24.8 to 7.9 ns/call, thread alert from 1.92 to 0.49 µs per round trip, and WaitOnAddress from 1.35 to 0.34 µs per round trip. VirtualQuery stress reported 6.37 million queries and 18,572 mutations without errors. The tested mid-syscall FP/XMM, fault and exception cases passed.
- Scope: author-reported run on the patched Wine build. The standalone results cover the scenarios reported in the pull request.
- Source: https://github.com/aurora-silicon/aurora-steam-native/pull/40
