# Mesa #1927 Borealis install and loader smoke on J613

The contributor tested exact head `12a40968d609ba856b5db020af7de7ffcd191da3` on J613 (M3, T8122, G15G C0) with kernel `7.3.0-1-56.202612052251-ARCH`. The staged ARM64 install used `libvulkan_aurora.so`, `aurora_icd.aarch64.json` and `00-borealis-defaults.conf`.

With the staged ICD and drirc paths, Vulkan reported driver name `Borealis`, driver info `Mesa 26.3.0-devel (git-12a40968d6), Borealis` and API version 1.4.363. A GPU fill and copy of a 64 KiB buffer matched all 16,384 expected words on host readback. The report records zero faults, hangs or kernel warnings.

The run used a staged overlay. System-wide distro installation and full Vulkan CTS remain outside this result.

[Exact-head native report](https://github.com/aurora-silicon/mesa/pull/1927#issuecomment-7458327270)
