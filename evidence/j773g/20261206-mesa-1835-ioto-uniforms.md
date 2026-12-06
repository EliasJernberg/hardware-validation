# Mesa #1835 Ioto uniform and resolve smoke on J773g

DjDeveloperr reports a Borealis smoke run at exact Mesa `c95a343c212d1f176265e143d32a79528be71622` on J773g (T8132, G16G B0), using stock kernel `7.3.0-j773g-w4248`. Loader tracing confirmed the temporary Vulkan ICD, whose SHA-256 was `41684bd1360f672cfaf021a1fe12e47817c0cf2108e1bb3155d8d5058bb06301`.

The Vulkan device probe, chain compute, convolution and deferred-render workloads passed. The workloads reported 227.8 µs, 732.6 µs and 466.2 µs. The stock driver was unchanged, the overlay was removed and the GPU error count was unchanged with zero recoveries or hang kills. Synthetic bounds controls are in the host unit suite.

[Exact-head hardware report](https://github.com/aurora-silicon/mesa/pull/1835#issuecomment-7451875212)
