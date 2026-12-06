# Mesa #1796 software vertex processing on J773g

J773g ran the exact Mesa `71a79af87f0c367b8f8cef9c3f881e5b28f10850` Gallium EGL/GLES 3.2 overlay on stock kernel `7.3.0-j773g-w4248`. Transform feedback on a 16-bit indexed triangle strip with a vertex-stage texture read produced six vertices and matched the CPU reference and stock Gallium at CRC `6b9666eb`. The runner reported no GL errors, GPU recoveries, or hangs and verified the stock driver after removing the overlay. This row exercised a draw with bound vertex state.

[Exact hardware result](https://github.com/aurora-silicon/mesa/pull/1796#issuecomment-7448661384)
