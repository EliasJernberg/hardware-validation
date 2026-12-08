# Aura #738 Stage 2 non-regression at 1bc1b593

GX-ROWS built exact `1bc1b593aa0acf14f30213c230b1fee6acbd7010`. The release artifact was 4,096,000 bytes with SHA-256 prefix `140626a3e3dae122` and Stage 2 version `1.0.0b20-85-g1bc1b593`. All 12 focused ANE preload and T8152 audio DT tests passed.

| Mac | Trial boot | Saved return |
| --- | --- | --- |
| J700 (T8140) | 361fef3d | 83b436c5 |
| J616s (T6040) | 0f7559d6 | 65e33c90 |

Both guarded trials reached Linux `7.3.0-669c36d9743b-47910677095.1-aurora-edge` with zero kernel errors, zero failed units, and SELinux enforcing. The saved boot binary was unchanged and the trial marker was clear after each restore. The result covers Stage 2 boot non-regression on these two machines. Direct T8152 ANE handoff is outside these two trials. [Native receipt](https://github.com/aurora-silicon/aura/pull/738#issuecomment-7532929961)
