# Linux #5149 J713 camera lifecycle and saved return

- PR https://github.com/aurora-silicon/linux/pull/5149
- Exact source `e6831c7639db4af420bb847a0925330b9ec2ce1c` with matching J713 DTB. NOTCH-PRIVACY ran a guarded Fedora one-shot and retained kernel traces without recording pictures. Tainted evidence: no.

| Trial | Observation |
| --- | --- |
| Fresh stream with panel off | STREAMON returned ENODEV with zero userspace dequeues and zero presentations. The driver recorded four completions during refusal cleanup, followed by one VB2 done-list warning. |
| Fresh stream after panel on | 20 valid dequeues. The indicator presented 258.345 ms before the first matched completion. |
| Held stream through DPMS off and relight | 51 valid dequeues during panel-off and 88 in the measured relit interval. The indicator plane was detached in the immediate relight snapshot. Its visible return remains unverified. |
| Held stream through s2idle | Same capture continued with 106 resumed dequeues. The indicator presented 265.382 ms before the first matched completion. |
| Fresh stream after idle s2idle | 20 valid dequeues. The indicator presented 265.433 ms before the first matched completion. |

Both saved kernel and boot entry were verified on restore, with SELinux enforcing and zero failed units. Physical lid transitions and the comparative power measurement remain open. The short sensor readback only checked that the AC power sensors were available.
