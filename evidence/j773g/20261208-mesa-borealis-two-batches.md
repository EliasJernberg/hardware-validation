# J773g Borealis Vulkan regression batches

The contributor ran both batches on J773g (T8132, G16G B0, AGX3B) with stock kernel `7.3.0-j773g-w4248` and Mesa shader caching disabled. Both batches used `aurora-wip` base `1a41da334423c8112578057f892e3aa3adf198bf`.

The first batch passed all 1,812 supported dEQP Vulkan cases, with 449 unsupported and zero failures, warnings or GPU faults. It included API smoke, graphics, compute, draw, subgroup, storage-buffer and binary semaphore cases. The contributor reported these source pins:

| PR | Pinned source |
| --- | --- |
| [#2088](https://github.com/aurora-silicon/mesa/pull/2088#issuecomment-7492295194) | `8c971832b9c153412f20d657bb410e47440858c7` |
| [#2089](https://github.com/aurora-silicon/mesa/pull/2089#issuecomment-7492294278) | `ebec87239676f200bf0f2704c297d962ce4aa951` |
| [#2090](https://github.com/aurora-silicon/mesa/pull/2090#issuecomment-7492296017) | `5975670d6916e966e661a3ade59d017843cd5384` |
| [#2091](https://github.com/aurora-silicon/mesa/pull/2091#issuecomment-7492296802) | `c857f62914120431b8d0b9dd8310b752bf07ec0f` |

The second batch passed all 1,835 supported dEQP Vulkan cases, with 449 unsupported and zero failures, warnings or GPU faults. It included image, compute and transfer synchronization cases. The contributor pinned [#2087](https://github.com/aurora-silicon/mesa/pull/2087#issuecomment-7492428608) at `1b58215ca93fbba29cefadbca9b8d6083c28e873` and [#2092](https://github.com/aurora-silicon/mesa/pull/2092#issuecomment-7492427746) at `750235ee0e8227f16eed8d75ba6026b4eb631c69`.

The reported pins identify each batch. In the first batch #2088 and #2089 both touch the compiler spill source. The second batch uses disjoint source paths. Combined driver digests were unreported. The second batch exercises AGX3B regression behavior. The #2092 scheduling change targets AGX3C.
