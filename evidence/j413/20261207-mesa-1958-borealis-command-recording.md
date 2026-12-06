# Mesa #1958 on J413

- Revision: `b2147e788ed2be8a00ed5ae0efed7bbb486786d6`; reported Vulkan library SHA-256 `943883d7b2aa42519fc2165b99fcb7b78333854a6db85239f9921999ca44a611`.
- Target: MacBook Air M2, J413, T8112, G14G B0, Linux 7.3.0.
- Result: The reporter recorded 268 Asahi passes, zero failures and two skips. All 20 Vulkan frames matched the compute and color attachment readbacks. The run exercised secondary compute and dynamic-rendering graphics command buffers, identical and changed dynamic offsets, and resets on a mixed clean/dirty command pool. The reporter observed zero GPU faults, timeouts or warnings.
- Scope: Native G14G coverage. M5/G17P launch-cache and pass-merge changes have unit coverage in this report; the native run used G14G only.
- Source: https://github.com/aurora-silicon/mesa/pull/1958#issuecomment-7462831917
