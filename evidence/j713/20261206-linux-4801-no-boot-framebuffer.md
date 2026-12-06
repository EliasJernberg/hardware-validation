# J713 firmware-27 default framebuffer diagnostic

The contributor reports a J713 M4 MacBook Air (T8132, firmware 27.2)
booted with the default command line on combined candidate
`7.3.0-j713-cand-25b729501+` based on `eee0f7bf9759`. The report
identifies [Linux #4801](https://github.com/aurora-silicon/linux/pull/4801)
head `e5c886d440828f4cabcf56a738a4f23413b15dec` as present unchanged.
The combined commit was unavailable for independent verification
and the Aura version was unspecified.

The internal eDP connector was active. The boot recorded the expected
absence of a boot framebuffer at info level, zero unsupported-layout
errors, zero DCP errors, and zero failed units. The contributor also
reported 107/107 Apple DCP selftests.
