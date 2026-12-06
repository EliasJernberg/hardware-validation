# Lily #100 MoE scale-before-product recheck on J616s M4 Pro

The contributor reports J616s M4 Pro (T6040) with Borealis at Lily head `ad736833130740954fb08ca7cd86275498b27743`. Fourteen tests passed, including the Q4_K/Q5_K zero-weight cancellation, the IQ4_XS zero-scale high-range case, the 1024-column MoE gate loop and ten metal-interface tests. Across three paired decode runs the reported median rose from 58.25 to 58.35 tok/s at 128p/64d. Real-text 512p/32d went from 57.3 to 57.7 tok/s, with 32/32 matching tokens and digest `87b6459b39f336c8`. No kernel pin was reported.

[Exact replacement test report](https://github.com/aurora-silicon/aurora-lily/pull/100#issuecomment-7450328858)

[PR test and benchmark details](https://github.com/aurora-silicon/aurora-lily/pull/100)
