# Linux #4938 J713 DCP address translation

- DT revision: `e620f14f42e1d1d720ed72f81fd9fc437b65866c`, reported J713 DTB SHA prefix `59cec2bc8cdb`.
- Target: J713 M4 Air, T8132, firmware 27.2. Guarded one-shot reused the released 5afe919c kernel with the exact DTB.
- Result: The stock DTB produced four address/size-cell warnings and two invalid IOMMU address translations. The replacement produced zero such warnings or errors, bound all three DCPs, passed three GPU checks and resumed from s2idle. The tester reports restoration to the saved default.
- Scope: exact DTB feature trial on a released kernel.
- Source: https://github.com/aurora-silicon/linux/pull/4938
