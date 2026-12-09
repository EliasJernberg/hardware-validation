# Linux #4716 earlier internal-panel regression checks

J413 ran exact `15f6d59896f1abd6a02c2b95a53ad402459e5adf` with its built DTBs. Its internal display passed DCP 2/2 before and after s2idle, GPU smoke 3/3, and zero oops. Two known init-props messages were present. [Exact older-head run](https://github.com/aurora-silicon/linux/pull/4716#issuecomment-7454676043)

A second guarded trial used combined kernel `775f4f804427` including this older PR head. Internal panels and Vulkan smoke passed on J413, J700, and J616s. J700 and J616s passed RTC wake and display recovery. J413 skipped s2idle in this combined trial. All three reported zero warnings or oops and restored the saved configuration. These reports cover internal-panel behavior. The current `b6131d5a` external Type-C HDR row remains due. [Combined trial](https://github.com/aurora-silicon/linux/pull/4716#issuecomment-7485922937)
