# J714s CLPC cold-wake change idle power

The [Linux #4230 author](https://github.com/aurora-silicon/linux/pull/4230)
reports that source `78de4b63d442` was included in combined Boot #11
`e7ab6d7b65c2`, with other PRs and local patches. The same-kernel
switch approximates the old sampling behavior. Six 120-second
idle windows per arm measured 17.218 W (16.796–17.972) enabled
and 17.107 W (16.713–17.280) disabled. The ranges overlap. The author
reports no CLPC warnings. This records an idle A/B on the earlier
included source revision.
