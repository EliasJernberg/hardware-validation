# aurora-lily#126 exact-head 2-family Borealis Vulkan verification (K114s M5 Pro + J616s M4 Pro)

- **PR:** https://github.com/aurora-silicon/aurora-lily/pull/126
- **Exact head:** `0360866d597f29e535a1b7cb0984d86df17b2cfc` (archive sha256 `c9c1ba8b70e7017bbe95386f167689f9a3e76e84c54eb96200586f3e03f559e4`, binary sha256 `4293fc182a352382ad0a1adb181fcea45b4023530059681910a183ce85d598df`)
- **Merge-base A/B control:** `d6b916017addcd4532b8d33d2762ee47983a1833` (archive sha256 `ad7a5c5af6f833c76fb2cab54012f78333dd20834b590e9015ea03fee89f378e`, binary sha256 `7fcff5c817c5a8270454d9fb2b9dd4fb594653f2f9e9868bc8aa12e8c24cd64d`)
- **PR receipt:** https://github.com/aurora-silicon/aurora-lily/pull/126#issuecomment-7489689980
- **Saved kernel:** `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` (zero reboot, SELinux `Enforcing`, 0 failed units)

| Board | GPU | Boot ID | `moe` | `quant` | `hc` | `skinny` | Fault delta | Verdict |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `k114s` | `G17S B1` (M5 Pro) | `1f2105ad-edab-47ef-9dfa-249fc87fc56d` | 12/12 PASS | 21/21 PASS | 10/10 PASS | 18/18 + 2 pre-existing `d6b91601` base fails | 0 | PASS (0 regressions) |
| `j616s` | `G16S B1` (M4 Pro) | `365aac25-23f3-489d-ab9f-915765474622` | 12/12 PASS | 14/14 non-matrix PASS | 10/10 PASS | 18/18 + 2 pre-existing `d6b91601` base fails | 0 | PASS (0 regressions) |
