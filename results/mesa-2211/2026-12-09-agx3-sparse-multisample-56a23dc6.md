# Mesa #2211 sparse multisampling on three native AGX3 families

The author refreshed the format queries and sparse residency probe at `56a23dc6a34ef9b3a54cee4bcbe554f4ec57f00a`. On each GPU, `OpImageSparseFetch` returned the expected residency for bound and unbound tiles, including dynamic unbind and rebind, across five block sizes at 2x and 4x with one and two layers. The author reported zero GPU faults and zero CTS failures. Tainted evidence: no. [Consolidated exact-head results](https://github.com/aurora-silicon/mesa/pull/2211#issuecomment-7538689890)

| GPU | Standalone residency probe | General format CTS | Sparse format CTS | Sparse binding CTS |
| --- | --- | --- | --- | --- |
| G15S B1 | 20/20 | 1,186/1,186 | 1,110/1,110 | 22/66 |
| G16G B0 | 20/20 | 1,186/1,186 | 1,110/1,110 | 22/66 |
| G17P B1 | 20/20 | 1,186/1,186 | 1,110/1,110 | 22/66 |

The unrun binding cases were `NotSupported`. G16G still skipped all 44 CTS strict-residency cases. The standalone probe covers fetch residency on G15S and G16G. G17P also passed 22 of 44 CTS residency cases. [G15S results](https://github.com/aurora-silicon/mesa/pull/2211#issuecomment-7538662140) [G16G results](https://github.com/aurora-silicon/mesa/pull/2211#issuecomment-7538663535)
