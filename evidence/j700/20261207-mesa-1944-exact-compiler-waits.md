# Mesa 1944 J700 compiler and CTS

The [J700 report](https://github.com/aurora-silicon/mesa/pull/1944#issuecomment-7460454719)
identifies Mesa #1944 head f63ad688c24167e67a2bbc54368580f92635f063.
Dynamic loader logs verified the staged Vulkan and GLES libraries.
Both focused tests passed, including the split-half carrier case.
Full AGX tests passed 2,231 executed cases with one skip.
Vulkan CTS passed 234 executed cases with five unsupported, and
GLES3 CTS passed 180/180. No GPU faults or driver warnings were reported.
