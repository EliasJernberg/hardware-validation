# Linux #4912 G16 submit refusal on J773g

- Revision: reported guarded trial with the exact G16 driver changes at `254122d287762d0ee4a64e97de97fc64aebc43c6`; kernel `7.3.0-j773g-w4248-j773g-p11`, Mesa overlay `a7025f1f8ef`.
- Target: J773g, Apple M4 T8132, G16G B0.
- Result: GET_PARAMS exposed bit 48. Vulkan CTS recorded 29/29 basic synchronization passes, 203/203 indexed draw passes, and 61 mesh smoke passes with six unsupported. The reporter observed zero GPU faults or warnings.
- Scope: Capability readback and ordinary CTS. The hardware report does not include forced pre-publication or post-publication ENOMEM/ENOSPC.
- Source: https://github.com/aurora-silicon/linux/pull/4912
