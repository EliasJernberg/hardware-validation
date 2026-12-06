# Lily #96 causal prefill recheck on J616s

At exact Lily head `ed4bb8f42665f2e70a81720d626b2e8b8d8e7984`, the contributor reported 25/25 applicable attention tests and 10/10 backend tests on J616s M4 Pro with Borealis. The 512-token and 2048-token prefill kernel timings were 6.693 ms and 82.810 ms, respectively. The reported tiled baseline for 2048 tokens was 143.475 ms. The real-text decode reproduced all 32 greedy tokens byte-for-byte. The measurements apply to the stated configuration and inputs.

[Contributor result](https://github.com/aurora-silicon/aurora-lily/pull/96#issuecomment-7447942944)
