# Linux k-batch20 source lineage

The K114S, J616s and J700 logs in [the batch20 evidence commit](https://github.com/aurora-silicon/hardware-validation/commit/9336a524) identify the test kernel as `477cea845a530be05a7ebec37d71dff5602451a8`. The batch manifest and local Git ancestry identify these PR revisions:

| Linux PR | PR head included in the test kernel | PR changed-file blobs matching the final tree |
| --- | --- | --- |
| #4546 | `51e256b47dd8a0160d7f6a99086f90c49f6b4ba5` | 4/5, including all three production files |
| #4411 | `0ef60a8027d5002a82215308c91dbe8513c1a41a` | 0/2 |
| #4319 | `aa4041e768918841bdcc4d3c616eed58fc69be59` | 5/8 |
| #4167 | `bbe3b6eff2a3f74ce42419b53b3cee9c6bfab809` | 1/1 |

The full revisions above come from the tested integration tree. The
PR comments reported different full strings. The hardware scope comes
from the original logs. The batch did not run the J414s warm-restart,
T8122 dock, or J514s sleep scenarios.
