# J773g Borealis varying output limits

The contributor tested Mesa `ba2da357367988b7880a976616027c8ee4ed4271`
on J773g (M4, G16G B0) with Linux `8ea27212acca`. The test report names
the built overlay and its SHA-256. The Aura Stage 2 identity is unspecified.

- Vulkan reported 128 for each of the vertex-output, tessellation-evaluation
  output, geometry-output and fragment-input component limits.
- dEQP passed 69/69 varying-linkage cases, 972/972 interface vector-length
  cases and 360/360 decoration-mismatch cases. The physical-device property
  group passed 1,300 cases, with 920 unsupported and zero failures.
- The contributor reported 521/521 capability checks and zero GPU faults.
  An independent host run passed the same 521 checks using GCC and Clang at
  the PR head and GitHub's merge preview.

[Contributor's test report](https://github.com/aurora-silicon/mesa/pull/1890)
