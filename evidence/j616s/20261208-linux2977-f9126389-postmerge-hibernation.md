# Linux #2977 J616s post-merge hibernation

The J616S-FW272 lane tested Linux main `f91263897c109bd74d5c1aef5be044f4f2a06388`
on J616s with the 26.6.2 stub. Both restores returned 0 in 25.3 s and 24.7 s.
Wi-Fi and the SD reader remained in D3cold on both restores, and both restored
sessions reset after about 200 s. The machine was restored to its saved default.
This is a post-merge result, attributed to the tested main SHA.

[Hardware result](https://github.com/aurora-silicon/linux/pull/2977#issuecomment-7508407866)
[Follow-up issue](https://github.com/aurora-silicon/linux/issues/5118)
[Later forced-cold PCIe result](https://github.com/aurora-silicon/linux/pull/5162)
