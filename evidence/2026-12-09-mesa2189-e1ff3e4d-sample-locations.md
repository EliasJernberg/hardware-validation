# Mesa #2189 native sample-location and resolve checks

At exact `e1ff3e4dbbcdb892457851927ecbf275c0041449`, J773g passed the selected resolve and multisample CTS cases without GPU faults. Three-run medians against `ed8956b9e02` went from 0.773 to 0.745 seconds for the 1,000-case m10 resolve group and from 0.567 to 0.562 seconds for the 611-case renderpass2 resolve group. [J773g result](https://github.com/aurora-silicon/mesa/pull/2189#issuecomment-7535541328)

J516s (G15S B1, boot `848f61e0`) advertised variable sample locations, passed the native feature defaults test, and passed 422 Vulkan CTS cases with zero failures or new GPU faults. The selected groups reported 602 unsupported cases. [J516s result](https://github.com/aurora-silicon/mesa/pull/2189#issuecomment-7535582297)

J700 (G17P B1, boot `a87f7be0`) advertised variable sample locations and passed 864 Vulkan CTS cases with zero failures or new GPU faults. The two multisample groups reported 1,156 unsupported cases in total. [J700 result](https://github.com/aurora-silicon/mesa/pull/2189#issuecomment-7535674108)

J714s (T6050, G17S B1, HAL300) also advertised variable sample locations and passed 1,933 Vulkan CTS cases on the exact head. The run recorded 1,155 skips, zero failures or crashes, and zero new GPU or driver warnings. [J714s result](https://github.com/aurora-silicon/mesa/pull/2189#issuecomment-7535834249)
