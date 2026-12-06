# Linux #4920 J616c multitouch behavior

- PR revision: `f536655295365e0e6c99d11b2724626a5233493c`.
- Build: author reports clean DTB compilation at that revision for J614c and J616c. The live J616c NixOS kernel reports matching target properties and a working Apple MTP trackpad.
- Result: the live input device advertised ABS_MT_TOOL_TYPE, MTP haptics initialized without DT warnings, and the tester reports palm rejection while typing with normal pointing, two-finger scrolling and force-click haptics.
- Scope: native feature verification on J616c. The running kernel source SHA and a native J614c trial are absent from the report.
- Source: https://github.com/aurora-silicon/linux/pull/4920
