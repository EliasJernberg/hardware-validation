# J713 G16G sparse probe referenced by Mesa #2170

GPU-UNGATE tested the saved J713 (G16G) kernel `7.3.0-669c36d9` with userspace overlays. Baseline Mesa `8ae7e240` passed the selected sparse buffer (70), 2D image (102) and 3D R32 (6) cases. A separate experimental overlay encountered kernel submission rejection before GPU execution. The capture recorded zero GPU faults. The run therefore leaves G16G hardware soft-fault behavior unmeasured.

The operator verified the saved kernel was unchanged, removed the temporary overlay and released both machine aliases. Mesa #2170 at `831705b5919f62267ed5e13c798af075d06a4e1e` documents the observation. The experiment is outside the PR changes. [Documentation and hardware summary](https://github.com/aurora-silicon/mesa/pull/2170)
