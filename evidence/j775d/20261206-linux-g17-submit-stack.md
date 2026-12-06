# J775D G17 submit stack smoke tests

Reported by the J775D operator using 27.2 dual-die firmware, Aura
aura-main-90b2157a and Borealis Mesa 6afd37b570. Each arm included
Linux #3989 to boot J775D past deferred probe.

| Linux PR and tested head | Main base | Kit ID | Boot |
| --- | --- | --- | --- |
| [#3704 at 30209c128cce](https://github.com/aurora-silicon/linux/pull/3704#issuecomment-7454666758) | 254154c4fbe5 | ef86a5860e925f1f | 67 s |
| [#4348 at 6600e3adf41e](https://github.com/aurora-silicon/linux/pull/4348#issuecomment-7454667051) | 254154c4fbe5 | f8327294eb36a902 | 68 s |
| [#3976 at 3405c24be11f](https://github.com/aurora-silicon/linux/pull/3976#issuecomment-7454667323) | 1800b3669baf | 319b50fa6b1850cb | 68 s |

Each arm initialized the render node and passed all 8 Vulkan smoke,
80 supported basic compute and 7 timeline semaphore cases. One
compute case was unsupported on each arm. All five concurrent clients
exited successfully on each arm, with zero GPU faults, timeouts or
resets reported. The J775D trials covered smoke and concurrency.
MemoryMax pressure coverage and the refreshed PR heads remain open.
