# Linux #4912 J516s submit-refusal batch validation

- Reported PR revision: `6abf71330b69bbb9c7b4355b92673f06effab4c3`.
- Booted build: `7.3.0-m3fix-m3p155`, guarded one-shot on J516s (T6030, G15S B1, firmware 27.2). The tester reports a batch on main `b252e32bd5e7` with Linux #4912, #4902, #4903 and #4893. Boot ID `4d48bb23-138c-4adf-a4a2-60d7e2be2470`.
- Result: 12/12 CPUs online and no GPU faults or warnings. The DRM params ioctl reported submit-refusal feature bit 48 set. Borealis at `483d68732624` passed Vulkan synchronization 29/29, indexed draw 203/203 and mesh shader smoke 61/67 with six unsupported and zero failures. Submit-refusal and sparse-tiles host tests each passed 4/4. The five-second s2idle test resumed without GPU faults.
- Scope: tester-reported batch coverage. The report does not supply a final kernel source commit or blob manifest for the booted build. The feature probe confirms the bit is present. Vulkan CTS exercises successful submissions, while the two focused host suites cover refusal. The tester reported a pre-existing failed stock speaker safety unit on this machine, which uses speakerguardd v2.
- Source: https://github.com/aurora-silicon/linux/pull/4912#issuecomment-7464848625
