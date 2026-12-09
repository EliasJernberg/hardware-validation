# Mesa #2213 NVK depth and stencil attachment clears on GP104

The author ran VK-GL-CTS `c9056165` on a GTX 1080 (GP104) attached to an x86 host. The fixed tree is `a6496ead1413` plus the single clear change, matching Mesa `daaeef57255e2c0e5fac4b8e7a42852b70453dcb`. The 14,413-case selection covers unused clear attachments in RenderPass 1, RenderPass 2 and dynamic rendering with primary, partial-secondary and complete-secondary command buffers. It also includes the attachment-clear group. Tainted evidence: no. [Author test report and commit](https://github.com/aurora-silicon/mesa/pull/2213)

| Build | Pass | Fail | Not supported |
| --- | --- | --- | --- |
| `a6496ead1413` plus #2136 and #2180 | 5,633 | 12 | 8,768 |
| `daaeef57255e` | 5,645 | 0 | 8,768 |

All 12 fixes were dynamic rendering cases for depth-only or stencil-only attachment use with both aspects in the clear mask. The author reported zero GPU faults on the fixed test tree.
