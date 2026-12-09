# Mesa #2188 refreshed depth-bias results

At exact `58b8e1e0e55168e1a2f13d3ef6ff611e95914a7b`, the author reported 60/60 float dynamic-state cases, 4,020/4,020 depth-bias rasterization cases, and 8/8 smoke tests passing on J773g (G16G). [J773g exact-head report](https://github.com/aurora-silicon/mesa/pull/2188#issuecomment-7535278152)

J516s (G15S B1, boot `848f61e0`) at the same head passed eight supported float dynamic-state cases with eight unsupported, 1,340/1,340 D16_UNORM cases, 1,340/1,340 D32_SFLOAT cases, and 8/8 smoke tests. Neither refreshed device reported GPU faults. [J516s exact-head report](https://github.com/aurora-silicon/mesa/pull/2188#issuecomment-7535333504)

The earlier `1ca4d40234b858cf3c08c8afbf4f8f17a29b8667` overlay on J700 (G17P B1) passed 60/60 float dynamic-state cases and all 5,400 supported depth-bias rasterization cases. A direct comparison of the five PR files across heads shows runtime comment edits and the release-mode unit-test assertion fix. The J700 run belongs to the earlier overlay. [J700 earlier-head report](https://github.com/aurora-silicon/mesa/pull/2188#issuecomment-7535025839)
