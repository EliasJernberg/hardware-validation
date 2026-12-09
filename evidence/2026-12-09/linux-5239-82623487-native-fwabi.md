# Linux #5239 native firmware-inventory checks

The operator ran the firmware-inventory tool tests at Linux `82623487a62d4c6eb7cf6e695cce39086e2b485c` on native arm64 J700 and J316s. The strict sweep passed on both machines with zero failures or warnings. Each machine passed all nine tool suites, including the inventory check for 157 rows and 49 generated entries. These are host tool verification results. Tainted evidence: no. [Exact-head test report](https://github.com/aurora-silicon/linux/pull/5239#issuecomment-7538951104)
