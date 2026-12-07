# Fedora #656 native bootchain tests on J615

The contributor reported a read-only PASS on a J615 MacBook Air M3 (T8122) for fedora-aurora head d9cbe03e8d90da9cc3cd8b70b60ca04afe8ab6a7. The Mac ran Fedora 45 aarch64, Edge kernel 7.3.0-f5f6446c0265-47515862135.1-aurora-edge and Stage 1 1.0.0b13-g3d517e63.

All 175 tests in packages/update-aura/test_bootchain.py passed natively. The report records zero failed units and no reboot.

[Contributor’s exact-head test report](https://github.com/aurora-silicon/fedora-aurora/pull/656#issuecomment-7486301588)
