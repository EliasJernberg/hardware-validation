# Mesa #2211 native sparse multisample results on J700

- Exact head `45a1e281f5a27b640397b304bc42a3e6f81fcba5`. J700 (G17P B1) reported sparse residency support for 2x and 4x. The author reports 22/44 supported multisample residency cases and 22/66 supported multisample binding cases passed, with every supported format passing at both sample counts. [Native receipt](https://github.com/aurora-silicon/mesa/pull/2211)
- The 2D and 2D-array block shape groups each had 148 supported passes. Sparse image format properties passed 1,110/1,110, image format properties passed 1,186/1,186 and API smoke passed 8/8. No reported failures or GPU faults.
- The separate 20/20 graphics and compute probe used the earlier `2c4330af968` revision. [Exact review](https://github.com/aurora-silicon/mesa/pull/2211#pullrequestreview-6253248693)
