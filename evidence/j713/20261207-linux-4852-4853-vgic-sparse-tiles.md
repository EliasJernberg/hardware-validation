# J713 Linux #4852 and #4853 contributor checks

The contributor reports both results on J713, an M4 MacBook Air with T8132 B1. The reported candidate release is `7.3.0-j713-20261206+` over upstream main `9d46508f02b6`. The release identifies a combined candidate. Each report names the corresponding PR commit as included unchanged.

| PR and included commit | Reported result | Scope |
| --- | --- | --- |
| [Linux #4852](https://github.com/aurora-silicon/linux/pull/4852), `5c8fefcabe2e0f2f68f60e50261b31d76df484ff` | 10/10 CPUs online, no failed units or critical faults. GICv3 SEIS capability logged, VHE initialized, and KVM log listed traps `[G0G1D]`. | Host boot and vGIC initialization. Guest execution remains open. |
| [Linux #4853](https://github.com/aurora-silicon/linux/pull/4853), `40f11ea127e0ebc5b1689fbda29b8e4d8ad25dc9` | G16G B0 reported the sparse-tiles feature. Batched read-only zero-tile and read-write sink-tile maps and unbind passed. The unsupported flag combination returned EINVAL. GPU stress reported 16 passes, one sparse-churn skip and zero GPU faults. | Direct kernel interface on the combined candidate. Mesa Vulkan sparse binding remains open. |

Results are from the contributor's PR reports. Independent reviewer checks were limited to source and host tests.
