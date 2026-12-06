# J713 Linux #4902 internal-panel scaling and fastset

The [contributor](https://github.com/aurora-silicon/linux/pull/4902) reports a J713 M4 Air (T8132) trial on its internal 2560×1664 panel with firmware 27.2. The tested kernel `7.3.0-j713-20261206+` carried the PR commits through `755a5ffebc9e7e19c681000f56ef2f89178308d2` unchanged on main `9d46508f02b6`, with `user4k=on`.

The system booted with all ten CPUs online and zero failed units or DCP/DRM errors. Sway switched through all six virtual modes and returned to native mode without a `set_digital_out_mode` call. GNOME/Mutter exposed the virtual modes, switched to 2944×1912 at 2× scale, and recorded 16 completed DCP swaps with no physical timing change.

The trial covers internal-panel scaling and fastset on this candidate. External displays and notched-panel Macs remain outside the reported hardware coverage.
