# Linux #1998 J604 cutout regression in the native DTB comparison

On native arm64 J616s and J316s, DTC 1.8.1 rebuilt the same `t8132-j604.dtb` at Linux `f83b9fd0845e7430f5d91b867c30efd53f9f2c91` against merge base `5fd1eb97ff3f4f3e1278a9c6f8bd9172cf5754fb`. The decompiled candidate had the intended SD card-detect changes and had lost `apple,panel-cutout` after removal of `macbook-pro-14-lcd-camera-cutout.dtsi`. The sibling J713 DTB was byte-identical to the base. Tainted evidence: no. [Exact-head result](https://github.com/aurora-silicon/linux/pull/1998#issuecomment-7538879367)

Both hosts passed all 42 targeted host checks. The structural DTB regression remains a failure at this head. The operator paused candidate boot testing pending the include correction.
