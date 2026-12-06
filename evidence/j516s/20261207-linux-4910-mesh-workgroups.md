# Linux #4910 mesh workgroups on J516s

- Revision: `67729cba2bf3dee49977788862ba0eee110b3f16`, reported kernel `7.3.0-m3fix-m3p153`, Mesa `338b74476241`.
- Target: J516s, M3 Pro, T6030, G15S B1, firmware 26B123.
- Result: The reporter observed a 128-workgroup concurrency plateau in unconstrained configurations. The disabled-capability control refused the mesh spill pipeline. With the patch, the capability reported 128 and readbacks matched for dispatch sizes of 128, 256, 1024 and 2048. Mesh-shader CTS recorded 61 passes, six unsupported and zero failures or GPU faults.
- Scope: T6030 hardware only. The reported native trial does not measure sibling SoCs.
- Source: https://github.com/aurora-silicon/linux/pull/4910
