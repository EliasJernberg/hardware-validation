# Linux #5232 native firmware-inventory checks

The operator ran the firmware-inventory tool tests at Linux `823344aca296530427e6341f9aec655834754586` on native arm64 J616s and J316s. The strict sweep passed on both machines with zero failures or warnings. Each machine passed all nine tool suites, including the inventory check for 158 rows and 49 generated entries. These are host tool verification results. Tainted evidence: no. [Exact-head test report](https://github.com/aurora-silicon/linux/pull/5232#issuecomment-7539004738)
