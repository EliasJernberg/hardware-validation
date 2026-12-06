# J773g Borealis wide MSAA attachment reload

The contributor ran Mesa `95293e72d792064ddc8dd6e9afcc9233e2af81e0`
on J773g (M4, G16G B0), Linux `8ea27212acca` and firmware 27.2.
The report identifies the loaded overlay by SHA-256. The Aura Stage 2
identity is unspecified.

- 112/112 Vulkan reload cases passed. The set covered 46 single reloads
  at 2× and 4× and 66 uncovered-tile or merged-pass reloads at 2×, with
  wide integer and float attachments.
- dEQP multiview multisample passed 8/8. The author reports 952/952
  render-pass-merge checks and zero GPU faults.

[Contributor's test report](https://github.com/aurora-silicon/mesa/pull/1893)
