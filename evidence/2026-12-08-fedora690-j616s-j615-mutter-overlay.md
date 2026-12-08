# Fedora #690 Mutter overlay on J616s and J615

On 2026-12-08, GX-ROWS tested Fedora 45 aarch64 packages built for Fedora Aurora `0c89f4901cc56bb18127f1a648f7d04d80d21bea` on J616s (T6040) and J615 (T8122). Both ran saved kernel `7.3.0-669c36d9743b-47910677095.1-aurora-edge`. The operator extracted the packages with `rpm2cpio` and used `LD_LIBRARY_PATH` for the compositor. System RPMs remained unchanged.

Both machines passed. The package linked with zero missing symbols, exported library strings from the secondary GPU removal patch, and loaded the exact `libmutter-51.so.0.0.0` as verified in the compositor's process maps. Mutter started a headless Wayland compositor with a 1280×720 virtual monitor, initialized GBM and EGL on `/dev/dri/renderD128`, exposed its Wayland socket, and shut down cleanly.

The physical secondary eGPU hot-unplug and replug test on J473 remains pending.

| Package from artifact 16138318422 | SHA-256 |
| --- | --- |
| `mutter-51.1-30.fc45.aurora.aarch64.rpm` | `2d3bc35737a770261d45729e4da663f914ca2719bd55517dbd456a620a195be4` |
| `mutter-common-51.1-30.fc45.aurora.noarch.rpm` | `a0d74a093b06747b410a2ca39c250a16d068e887c8df3ea99fe57c847e2ca43b` |

[Native test report](https://github.com/aurora-silicon/fedora-aurora/pull/690#issuecomment-7507455279) · [CI package artifact](https://github.com/aurora-silicon/fedora-aurora/actions/runs/47994152100/artifacts/16138318422)
