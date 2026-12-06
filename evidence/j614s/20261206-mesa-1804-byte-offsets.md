# Mesa #1804 non-wrapping byte sibling offsets on J614s

The contributor reported a J614s M4 Pro test of exact Mesa `dbbca7d139932c954a1cd9d010a5a7a827b7d485`. SmolLM3-3B Q4_K generation at tg128 rose from 84.44 to 90.79 tokens/s, with bit-exact greedy decode and zero GPU faults. Q4_K matvec used 95 versus 103 GPRs and 644 versus 659 instructions. Q6_K stayed at 119 GPRs. All nine targeted M5FoldOffsets tests passed.

[Contributor exact-head result](https://github.com/aurora-silicon/mesa/pull/1804#issuecomment-7450182437)
