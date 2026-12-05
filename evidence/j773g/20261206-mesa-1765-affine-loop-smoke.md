# Mesa #1765 affine loop Vulkan preservation on J773g

DjDeveloperr reports a same-boot comparison on the M4 J773g with G16G B0 and stock kernel `7.3.0-j773g-w4248`. Exact Borealis candidate `b5334db4de4c66b002607a301eaf89d8530a32b1` and its direct parent matched the 64-lane CPU reference twice, CRC `03078722`. The candidate overlay SHA-256 was `b4b6275f66e928de879c8be7e90bf26692296d99fe0e29ef7aa535a9aab28e37`.

Both arms passed 16/16 Vulkan CTS compute and loop cases. GPUBench compute CRCs `8cec83c8` and `b022fbaf` matched with zero reported GPU faults. Temporary overlays were removed and stock graphics verified. This is a runtime preservation result. The host NIR suite covers the specific analysis and rematerialization findings. [Exact native J773g report](https://github.com/aurora-silicon/mesa/pull/1765#issuecomment-7446317865).
