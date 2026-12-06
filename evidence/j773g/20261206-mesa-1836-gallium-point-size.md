# Mesa #1836 Gallium point size on J773g

DjDeveloperr reports an OpenGL 4.6 smoke run at exact Mesa `f2a1282bc976af8276cdda003afdbe3c941002c5` on J773g (T8132, G16G B0), using stock kernel `7.3.0-j773g-w4248`. Loader tracing confirmed the temporary Gallium overlay with SHA-256 `dfb07ca18a2fc39240bc2d8e5d91a3d71ff69721adf40b63cd37d311583188fa`.

Fixed point size 8.0 rendered 64/64 pixels and shader point size 12.0 rendered 144/144 pixels with no GL errors. The query, transform-feedback, QBO and conditional-render suite passed three runs. The stock driver was unchanged, the overlay was removed and the GPU error count was unchanged with zero recoveries or hang kills. Synthetic NIR controls are in the host unit suite.

[Exact-head hardware report](https://github.com/aurora-silicon/mesa/pull/1836#issuecomment-7451875604)
