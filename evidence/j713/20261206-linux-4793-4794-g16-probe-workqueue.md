# J713 G16 memory accounting and workqueue selection

The contributor reports a J713 M4 MacBook Air (T8132, G16G B0,
16 GiB RAM) running candidate `7.3.0-j713-cand-25b729501+` on
upstream `eee0f7bf9759` with the default command line. The candidate
report identifies both PRs as present unchanged. The combined candidate
commit was unavailable for independent inspection. The Aura and firmware
versions were unspecified.

| PR | Reviewed head | Reported J713 result |
| --- | --- | --- |
| [Linux #4793](https://github.com/aurora-silicon/linux/pull/4793) | `e2c3b6b4d38e` | GPU memory accounting reported nonzero held, device unreclaimable and client unreclaimable limits, a 50% memory-limit parameter, and zero refusals. The Vulkan memory limit and churn cases passed. |
| [Linux #4794](https://github.com/aurora-silicon/linux/pull/4794) | `0e547fe78ac8` | Boot reported zero deprecated-workqueue warnings and zero new kernel errors. |

The shared Vulkan stress run passed all 16 executed cases, with one
sparse-churn case skipped. The contributor also reported 10 online CPUs
and zero failed units. This is a combined runtime report. Independent
host checks at the individual PR heads passed the ledger control and
detected its missing-configuration mutation, and passed the late-PB
control with all four mutations detected.
