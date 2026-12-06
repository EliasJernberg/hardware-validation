# J616s blend-constant restore regression

The [J616s report](https://github.com/aurora-silicon/mesa/pull/1946#issuecomment-7461283192)
identifies replacement head 72dfcfaedef747bded618aa9a192eab1c2b60c22
on M4 Pro. The full Asahi suite passed 268 tests. Live Vulkan
pixel readback passed after changing blend constants from A to B
through the fast path, then restoring A while a line-width change
forced the slow path to reuse a byte-identical root.
