# J714s M5 Pro compute retirement and render template cache

The contributor reports M5 Pro G17S B1 runs on J714s from the
rc66 and rc67 development stack. The linked reports identify the
runtime revisions separately from the reviewed PR heads.

| PR | Reviewed head | Reported runtime revisions | Result |
| --- | --- | --- | --- |
| [Linux #4798](https://github.com/aurora-silicon/linux/pull/4798) | `b0229144af22` | `6c9cea5d884a`, `a4e3e6dcec5f` | Empty slow polls fell from 2,627,584 to 170,643 and slow compute misses fell from 804,667 to 59,083. Heavy compute submit CPU time fell from 20.27 µs to 13.08 µs. |
| [Linux #4799](https://github.com/aurora-silicon/linux/pull/4799) | `3591044b449d` | `6c9cea5d884a`, `438301cab41c` | Reported 98.5% render template hit rate with no mismatched or unmapped templates. Light render submission time fell 6.1–8.6%. |

Both reports record zero GPU faults. Exact-head host controls passed
independently for the two PRs. The runtime rows describe the reported
development stack.
