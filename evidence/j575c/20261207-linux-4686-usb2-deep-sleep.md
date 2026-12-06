# Linux #4686 composite deep-sleep A/B on J575c

- J575c T6041, macOS 27.2.1 stub firmware, Aura 1.0.0b17-g1f77cab4.
- Control: Linux #3653 at 1e0a0ba5b149, 1/3 deep-sleep passes. DWC3 returned -110 after the first wake.
- With #4686 d3e945158740 applied on the same base: 3/3 deep-sleep passes, 15/15 USB devices intact across each wake, and zero DWC3 -110 or reported kernel/DART faults.
- Scope: composite validation on T6041. The standalone J616s exact-head row is tracked separately.
- Source: https://github.com/aurora-silicon/linux/pull/4686#issuecomment-7457218235
