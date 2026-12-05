# Linux #4602 J316s headless DisplayPort wiring

The native J316s trial used the exact `f9decd45387d06c7fe3019637fcb385e57674453` DTB (reported SHA-256 prefix `ee25e70644a2fd0f`) and signed `7.3.0-f5f6446c0265-47515862135.1-aurora-edge` kernel through a guarded one-shot. The saved boot configuration was restored after the trial. Enforcing and zero failed units were reported. [Exact DTB trial](https://github.com/aurora-silicon/linux/pull/4602#issuecomment-7444696438).

Four display crossbars, three DCPs and all six DCP Type-C muxes bound. DRM enumerated eight connectors and eight encoders across three CRTCs, up from five connectors. The three secondary DP connectors advertised CRTC mask `0x2`. Native smoke passed 42/42, graphics smoke passed 3/3 and RTC s2idle returned with all three DCPs bound and zero reported kernel errors. The trial was headless. Dual-monitor dock hotplug remains untested. [Native results](https://github.com/aurora-silicon/linux/pull/4602#issuecomment-7444696438).
