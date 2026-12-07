# Linux #5078 on J873g

The contributor reported a one-shot J873g boot at Linux `ebb005fb9b195f9d0b0dc3a3e9b794e20f5f329b` with Aura `1.0.0b19-g4d795572-dirty` and macOS 27.2 firmware.

SEP warm-attached in 611 ms, reached ready in 1,431 ms, and reported 12 endpoints. The key store opened, the trusted-key source registered, and the hardware RNG returned 32 bytes. The kernel correctly left the biometric device node absent. The contributor reported zero SEP or DART errors and zero failed units. Suspend and resume with SEP were outside the trial.

[Contributor's exact-head hardware report](https://github.com/aurora-silicon/linux/pull/5078)
