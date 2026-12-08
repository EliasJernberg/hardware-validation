# Mesa #2136 GTX 1080 coherence and conformance

The owner ran dEQP-VK with the exact Mesa driver
`0024ca2b3b4ad30037faba576a78888a86b3dc9a` on a GTX 1080 GP104 eGPU
over USB4 on a Lenovo Yoga x86 host. The baseline was the preceding
full driver overlay. In the 550-case targeted set, 29 message-passing
and three transitive failures became passes. The 11 remaining failures
were from query statistics, dynamic scissor state and a float64 atomic
case included in that set.

| dEQP-VK run | Before pass / fail / unsupported | Exact candidate pass / fail / unsupported |
| --- | ---: | ---: |
| 550-case targeted set | 465 / 43 / 42 | 497 / 11 / 42 |
| 16,115-case mustpass shard 0 | 6,521 / 6 / 9,588 | 6,525 / 2 / 9,588 |

Comparing the case results found no new failures or support-status
changes. This row covers GP104. The baseline overlay included two
experimental changes reported by the owner, and the candidate from the
exact PR tree independently reproduced the fixes.

[Exact candidate receipt](https://github.com/aurora-silicon/mesa/pull/2136)
