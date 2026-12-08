# Linux #5179 ANE non-waiting mmap and retry

- PR https://github.com/aurora-silicon/linux/pull/5179
- Exact head `c7d28f03ee8369a842e8a6668277068a64f504c6`. Guarded one-shot boots on J615 and J700 with candidate ANE modules.
- Tainted evidence: no.

| Mac | ANE family/backend | Invalid request while parked | Valid parked request and retry | In-place result after 15 s s2idle |
| --- | --- | --- | --- | --- |
| J615, T8122 | H15, shared H16 backend | EINVAL, remained suspended | EAGAIN in 1.036 ms, retry succeeded in 17.84 ms after 5 tries | 128/128 exact |
| J700, T8140 | H17, cold firmware backend | EINVAL, remained suspended | EAGAIN in 0.021 ms, retry succeeded in 29.43 ms after 6 tries | 4096/4096 exact |

Both hosts also passed concurrent blocking and nonblocking requests followed by retries with exact output. No new kernel errors were observed, and the saved boots were restored. The native hardware tests used a probe of the same retry contract described by [Aurora Lily #151](https://github.com/aurora-silicon/aurora-lily/pull/151).
