# Mesa #1747 F45 overlay on J473 and J616s

The lab ran exact Mesa `8d4e185dce23cd21d09910c32ba2ce22182f17e7` on J473 (M2 T8112) and J616s (M4 Pro T6040). Both passed Gallium GLES 3.2 FBO readback `[64,128,191,255]` and the Borealis Vulkan 1.4.363 probe. Both reported SELinux Enforcing and zero failed units. The tester verified the staged libraries in `/proc/self/maps` and removed the trial files. The public receipt does not specify a kernel build ID. [Exact bare-metal report](https://github.com/aurora-silicon/mesa/pull/1747#issuecomment-7444709597), [F45 overlay build](https://github.com/aurora-silicon/cloud-build/actions/runs/47564047214).

The overlay SHA-256 digests were `701d01d067fcc9715939b04f55cb4fd71f55c0c9e28dfc8b62eb493e63698b82` for Gallium and `91d1c7f691bcb9c6aab4dbf0c20bf6d508ec7e7c2c8cbe3221969f9cc301c911` for Borealis. The AGX3 descriptor-buffer texel bounds and PBE behavior have focused host-test coverage. Their Vulkan CTS or vkd3d-proton hardware test remains open.
