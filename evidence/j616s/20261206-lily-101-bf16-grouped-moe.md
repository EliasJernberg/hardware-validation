# Lily #101 native BF16 grouped MoE on J616s

At Lily head `5d4551c1d6f79e78a16a72551696317682f71966` the contributor reports M4 Pro (J616s / T6040) with Borealis. The report lists five grouped MoE tests passed, one FP16 fallback test passed, ten metal-interface tests passed and 30 shader validations. From the three-pair comparison against `9f3e67a`, 512p/1d rose from 651.3 to 685.6 tok/s with digest `af63cd4c8601d30f`; the 512p/32d real-text digest was unchanged at `87b6459b39f336c8` and throughput rose from 620.6 to 656.3 tok/s. The 2048p/1d and 2048p/32d comparisons report a BF16/FP16 tie rather than an identical digest. Kernel revision was not specified.

[Exact-head tests and paired measurements](https://github.com/aurora-silicon/aurora-lily/pull/101)
