# J616s narrow robust SSBO readback

The [Mesa #1953 author](https://github.com/aurora-silicon/mesa/pull/1953)
reports testing head 4fd8e2c7d33453f6e437e668d0ff033d6c3363de on
J616s M4 Pro. The Asahi suite passed 268 tests. Live Vulkan
robustBufferAccess2 readback covered null descriptors and sizes
1 through 32. The author reports zero failures across u16x4,
u16x8, u8x4 and u8x16 after the change, compared with 16/128
failures on u16x8 and 24/128 on u8x16 before the change.
