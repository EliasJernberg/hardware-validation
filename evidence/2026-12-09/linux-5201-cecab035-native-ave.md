# Linux #5201 AVE facts tooling after the main merge

GX-ROWS ran the native Arm64 tooling on J316s (T6000), J473 (T8112) and J713 (T8132) from a source archive of exact head `cecab035301113208f94197dd013c6aa2d47af0c`. All three passed JSON parsing, Python compilation, the AVE generator's check mode and the generator tests. Each matched all 18 generated AVE build keys against the hand-maintained tables, including 12 keys with build rows.

The tests ran in userspace with no reboot or settings changes. Their scope is host-tool and source-data consistency. The source update resolves the generated inventory conflict after merging current main. [Exact-head native report](https://github.com/aurora-silicon/linux/pull/5201#issuecomment-7531844052) · [Exact source](https://github.com/aurora-silicon/linux/commit/cecab035301113208f94197dd013c6aa2d47af0c)
