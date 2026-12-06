# Lily #100 streaming MoE decode on J616s M4 Pro

The contributor reports J616s M4 Pro (T6040) with Borealis at Lily head `5e207a48843044b5fd713da46023b632440c3be7`. The reported Qwen4-35B-A3B-UD-IQ4_NL interleaved comparison recorded 58.2 to 58.6 tok/s at 128p/64d with matching greedy digest `1e8b76e7cfae16b0`. At 512p/32d against `7dfb233`, decode rose from 57.3 to 57.8 tok/s with 32/32 matching tokens and digest `87b6459b39f336c8`. The report also records the exact MoE CPU comparisons across row counts, the neighboring Q8_0 controls and 10/10 metal-interface tests. No kernel revision was reported.

The result covers the reported test inputs. An independent host review found numerical failures with other accepted input values in the factored gate calculations.

[Exact-head J616s hardware and shader report](https://github.com/aurora-silicon/aurora-lily/pull/100)
