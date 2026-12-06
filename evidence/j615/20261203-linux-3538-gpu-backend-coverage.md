# Linux #3538 GPU backend coverage on J615

| Field | Result |
| --- | --- |
| Machine | J615 MacBook Air M3 (T8122), GPU firmware compatibility 27.2 |
| Tested revision | `4cec4d819c6c9512d08fe2f098da9ce41d74aeef`, running `7.3.0-mrows3538` |
| Baseline | Saved `7.3.0-aurora-edge` |
| Coverage | Both kernels selected the shared G16 backend. The M3 runtime changed by the PR did not run. |
| Observation | The report records the same G16 GPU-wide timeout on both kernels. The bystander and compositor received EIO. |
| Restore | Saved default restored, test kernel removed, SELinux enforcing, GPU working after reboot. |

The exact-head boot documents backend selection and the unchanged G16 behavior. Native qualification of the changed M3 runtime remains open. [Operator report](https://github.com/aurora-silicon/linux/pull/3538#issuecomment-7360541989) · [G16 tracking issue](https://github.com/aurora-silicon/linux/issues/4180)
