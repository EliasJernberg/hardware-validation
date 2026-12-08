# Aura #739 Stage 2 non-regression on J700 and J616s

GX-ROWS built exact `ff63d86d3340fc4b042f24671375f789c3d6a6ff` as Stage 2 `1.0.0b20-85-gff63d86d` (4,096,000 bytes, SHA-256 prefix `70be9ac0482e2e87`). The host suite recorded 26 passes and two skipped image-set tests.

| Mac | Trial boot | Saved return |
| --- | --- | --- |
| J700 (T8140) | 8f8dcc97 | 3f99edc9 |
| J616s (T6040) | c9a62c65 | c3a19e85 |

Both guarded Stage 2 trials reached Linux `7.3.0-669c36d9743b-47910677095.1-aurora-edge` with the internal display on, SELinux enforcing, zero kernel errors, and zero failed units. Both saved boots were restored. These trials cover Stage 2 non-regression on these machines. Direct T8152 suspend-to-RAM validation is outside their scope. [Native receipt](https://github.com/aurora-silicon/aura/pull/739#issuecomment-7533649518)
