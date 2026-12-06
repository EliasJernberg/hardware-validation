# Aurora Steam Native #35 private fence waits on J700

- Patch revision: `1adff826bb3120c00104068e664096dbc073e492`, applied without fuzz after #33.
- Target: J700 MacBook Neo (A18 Pro, G17P B1), Fedora `7.3.0-41.fc44.aurora.aarch64`, Borealis Mesa `3537e2392076`, native AArch64 vkd3d-proton. The reporter checked the exact loaded libraries.
- Result: aliased-signal ordering regression 10/10 in default mode and 10/10 in single-queue mode. Concurrent-signal stress passed all 13,001 assertions in each mode. The fence filters executed 196,392 and 173,676 assertions without failure. The queue filters reported 18,887,123 assertions with no failures or skips in both modes. No GPU faults or driver warnings were reported.
- Scope: exact patch on native AArch64; this run did not boot Windows PE. Previous performance measurements at a different revision are separate.
- Source: https://github.com/aurora-silicon/aurora-steam-native/pull/35#issuecomment-7454190975
