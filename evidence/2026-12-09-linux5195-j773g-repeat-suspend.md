# Linux #5195 J773g repeated suspend

The J773g M4 Mac mini ran a three-arm comparison on kernel base `1c415a208e16`. The full candidate used both driver changes from Linux `3a391da3197ebeeaef3f6a37fa948c3e1517340a`. Tainted evidence: no. [J773g comparison](https://github.com/aurora-silicon/linux/pull/5195)

| Arm | Result |
| --- | --- |
| Unmodified base | Both back-to-back deep-sleep trials failed to complete the sequence. |
| DWC3 completion change only | USB sleep notification recovered. Later attempts still failed in the Type-C PHY suspend path. |
| Both candidate modules | Five back-to-back deep sleeps, one s2idle and one immediate subsequent deep sleep passed, 7/7 in total. The external 4K display and USB, Wi-Fi and Bluetooth remained available. No kernel warnings or errors were reported. |
