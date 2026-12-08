# J413 microphone privacy indicator on display relight

The J413 M2 Air used a guarded one-shot boot with a firmware-27 DTB and microphone composite `2c472d74`. It combines Linux #5124 at `17e850f7`, the #5156 microphone changes, and the two Linux #5186 DCP commits `c5b1062d` and `88ae7574`. This composite leaves out the ISP changes. Tainted evidence: no. No audio was retained.

A PipeWire capture held across display off and back on kept recording. The new indicator generation was presented inside the display relight commit, 31 ms before the display-on marker. The indicator plane was back on the display after 0.3, 2, and 7 seconds. PipeWire capture held across suspend and capture started with the panel off both passed. In the observed request path, the indicator presented after 31.449 ms and the first user read arrived after 47.409 ms. The separate panel-off refusal check still passed.

The operator reported zero oops or DART faults, an available ANE device, and a successful return to the saved boot. This is microphone evidence on the DCP composite. The exact #5186 camera lifecycle row remains open. [Linux #5186](https://github.com/aurora-silicon/linux/pull/5186)
