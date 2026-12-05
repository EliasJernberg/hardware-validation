# J804 G18G GPU initialization

The Linux #4375 author reports a J804 M6 MacBook Pro boot at older source
`7f4850a54f0b3913330b8a61dee5d4f3825c163e` with the companion Aura work from
#359. Both GPU coprocessor mailboxes booted. The author observed both RTKit
roles, eight reserved-memory regions, and initialized GPU page tables, scheduler
and render targets. The report lists zero GPU errors and zero failed units.

At the rebased head `392727cdd82d0b3c26a59a41c58dd6d4dbdc90a7`, the J804 DTB
compiles and the GPU and both mailboxes resolve to compatible entries in the
new bindings. The runtime evidence is from the earlier source. Submitting
render or compute workloads was outside that boot trial.

[Author's J804 GPU initialization report](https://github.com/aurora-silicon/linux/pull/4375)
