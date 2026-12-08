# Linux #5124 J713 microphone indicator at DPMS relight

- PR https://github.com/aurora-silicon/linux/pull/5124
- MIC-HQ-CORE used test tree `b889c138`, containing `17e850f79fd027e87309734a7ce24118f35501f1` and the #5156 AOP fix. Tainted evidence: no.

The existing PipeWire capture continued across blanking and relight. The reserved indicator plane was detached before relight and remained detached at 0.3, 2 and 7 seconds after relight. The display trace shows no new indicator presentation in that interval. This is the failed DPMS leg of the trial.

See the [J713 camera lifecycle record](../entries/linux/pr-5149-e6831c76-j713-camera-lifecycle.md) for the corresponding camera observation.

## Sleep comparisons and saved return

Both PipeWire s2idle arms presented the indicator after wake. The idle arm presented 7 ms after its first post-wake request and then delivered audio. The held-capture arm presented 26 ms after the wake request and then delivered full-rate audio. A raw ALSA capture held across s2idle returned EIO on the trial and on the saved-kernel baseline. The physical lid stayed in place.

The operator restored saved kernel `669c36d9` with matching Stage 2, SELinux enforcing, zero failed units, successful boot and an empty next entry. The trial payload was removed and the J713 lease was released.
