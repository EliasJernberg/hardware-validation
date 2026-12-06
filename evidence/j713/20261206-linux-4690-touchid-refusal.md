# Linux #4690 Touch ID refusal on J713 M4 Air

The contributor ran kernel `7.3.0+` from Linux
`5f9f957008024114d7ca3c4e98a533f0d990646d` using the live edge DTBs
and Stage 2, with the default command line. This is evidence from
the exact kernel image with saved DTBs. The matching-DTB trial
remains open.

Three Touch ID symbols were present and both apple_sep and
macsmc_input bound. Verification immediately after boot returned
`verify-password-required-after-boot`. Both busy-window trace
counters stayed at zero. The RTC wake attempt did not enter suspend-to-idle. Two kernel messages were also seen on the saved kernel, involving DCP initialization properties and DFB layout.

The contributor reports SELinux enforcing, zero failed units, no
WARN/BUG/oops, and restoration of the saved kernel. The post-password
positive capture and the physical power-key press were outside
this test.

[Hardware test report](https://github.com/aurora-silicon/linux/pull/4690#issuecomment-7454588442)
