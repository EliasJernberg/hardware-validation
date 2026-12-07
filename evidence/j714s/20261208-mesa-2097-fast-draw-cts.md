# Mesa #2097 on J714s

The contributor reported testing Mesa `a4ce610356844bad5e84598d0d1fca51f1622a63` on the J714s M5 Pro, running `7.3.0-m5-fast`. The kernel commit and Aura version were unreported.

The reported dEQP-VK run passed 9,546 supported cases with zero failures and zero GPU faults. It covered API smoke (8), monolithic dynamic state (145), single-attribute vertex input (378), multiple-attribute vertex input (8,721), and descriptor buffers (294). Another 96 cases returned NotSupported. The contributor separately reported 367/367 x86_64 host unit tests passed.

[Contributor's exact-head hardware report](https://github.com/aurora-silicon/mesa/pull/2097)
