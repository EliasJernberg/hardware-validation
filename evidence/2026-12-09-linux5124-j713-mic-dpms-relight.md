# Linux #5124 J713 microphone indicator at DPMS relight

- PR https://github.com/aurora-silicon/linux/pull/5124
- MIC-HQ-CORE used test tree `b889c138`, containing `17e850f79fd027e87309734a7ce24118f35501f1` and the #5156 AOP fix. Tainted evidence: no.

The existing PipeWire capture continued across blanking and relight. The reserved indicator plane was detached before relight and remained detached at 0.3, 2 and 7 seconds after relight. The display trace shows no new indicator presentation in that interval. This records the DPMS leg of the trial. The final saved-return and additional sleep legs are tracked separately by the test owner.

See the [J713 camera lifecycle record](../entries/linux/pr-5149-e6831c76-j713-camera-lifecycle.md) for the corresponding camera observation.
