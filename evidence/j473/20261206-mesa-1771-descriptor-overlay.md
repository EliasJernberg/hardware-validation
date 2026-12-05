# Mesa #1771 sparse descriptor layout and Vulkan overlay

Fedora 45 Cloud Build run [47577926454](https://github.com/aurora-silicon/cloud-build/actions/runs/47577926454) built exact Mesa head `175c25817acb3d0c39cca94f6746d383166f409b`. All systems ran kernel `7.3.0-f5f6446c0265-47515862135.1-aurora-edge`.

| System | Native result |
| --- | --- |
| J473 (G14G B0) | Borealis mapped and sparse descriptor-set layout creation passed with a gap and zero-count binding. |
| J616s (G16S B1) | Borealis mapped, the sparse descriptor layout passed, render and compute passed, and all 10 short clients passed. |
| J700 (G17P B1) | Render and compute passed, along with all 10 short clients. |

Both render/compute systems had valid CRC `27c79e6d` and zero GPU fault delta. All systems reported SELinux Enforcing and zero failed units. The sparse layout probe covers layout creation. Targeted GPU descriptor indexing CTS remains separate. [Sparse layout receipt](https://github.com/aurora-silicon/mesa/pull/1771#issuecomment-7446987254) and [Vulkan smoke receipt](https://github.com/aurora-silicon/mesa/pull/1771#issuecomment-7446992190).
