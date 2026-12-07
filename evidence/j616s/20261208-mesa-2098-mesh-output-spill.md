# Mesa #2098 on J616s

The contributor reported testing Mesa `ab1a053ccf7d5ac014cdca0959e5fb3cbad20230` on the J616s M4 Pro with `7.3.0-m4.260`. The kernel reported `max_mesh_workgroups=256`. The kernel commit and Aura version were unreported.

The three previously rejected output shapes rendered byte-identically to their no-split references in 15/15 comparisons. Existing spill shapes matched 10/10, 525 Asahi and Vulkan tests passed, and GLES3 passed 392/392. The mesh CTS sweep had zero GPU recoveries. It had 138 failures and four flakes at the PR head, versus 78 failures on the base, with 1,384 unsupported on both. The contributor reported that all 77 initial pass-to-fail transitions were submission ENOSPC. In three alternating quiet reruns of the affected 1,386 cases, both revisions had 1,377 passes and nine unsupported in each round apart from one ENOSPC flake at the PR head in the third round.

[Contributor's exact-source hardware report](https://github.com/aurora-silicon/mesa/pull/2098)
