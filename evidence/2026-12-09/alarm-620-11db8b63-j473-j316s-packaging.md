# ALARM #620 native PipeWire packaging checks

J473 and J316s both ran silent native arm64 checks at `11db8b638daade6e70aa7eb8fb3f13e490cb8d52`. Shell syntax passed for the PipeWire package recipe, the BLAKE2 checksum of the mute-control patch matched the recipe, and the pin and PipeWire unit suites passed 11/11. These results cover the source package and unit suites. Tainted evidence: no. [Exact-head test report](https://github.com/aurora-silicon/alarm-aurora/pull/620#issuecomment-7539779990)
