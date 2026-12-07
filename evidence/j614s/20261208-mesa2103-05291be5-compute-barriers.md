# Mesa #2103 J614s compute barrier testing

The contributor tested Mesa head `05291be5ffd84d40165f9f22f9f715b96666b33b` on a J614s MacBook Pro with M4 Pro graphics. The live coherency stress test exercised 57,360 barriers across 4 KiB to 16 MiB buffers and reported zero data errors. The reported cases included storage buffers, atomics, a pre-warmed uniform buffer, image stores followed by texel fetches, and indirect dispatch. [Contributor result](https://github.com/aurora-silicon/mesa/pull/2103)

The reported run covers those workloads. A separate host replay exercises a sampled texel read after an unrelated storage-buffer dispatch within the same barrier scope.
