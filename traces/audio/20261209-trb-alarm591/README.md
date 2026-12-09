# 20261209-trb-alarm591

- **What it is:** Exact-head 2-family native `aarch64` packaging/pin verification for `aurora-silicon/alarm-aurora#591` (`pipewire: carry upstream's fixes for a graph cycle stalled by a client going idle`, exact head `52484774a2ba5bda548555859deed94ea2576c8c`, source archive sha256 `7e9641d259600fb2109edc47fa6049ac1350fe469794a9fe74edcbb598401db8`).
- **How it was captured:** Zero-reboot, silent native `aarch64` verification on two Apple Silicon families (`J616s` M4 Pro `T6040` and `K114s` M5 Pro `T6050`): `bash -n packages/pipewire/PKGBUILD`, `b2sum` verification of all 16 local sources (`16/17`, `pkgver=1.6.11 pkgrel=2.4`), and `python3 -m unittest -v tests/test_pins.py tests/test_pipewire.py` (`11/11 OK`). Complements earlier live PipeWire hardware verification on `J616s` (`4 XRUNs -> 0`) and `J413` (`M2` Arch Linux ARM) for the unchanged `PKGBUILD` and patches `1013`/`1014`.
- **Who uses it:** `aurora-silicon/alarm-aurora#591`, `TEST-ROWS-B`, `MERGETRAIN6`.
- **Tainted:** no.
