# Aurora Diag #35 live microphone routes on J713

DIAG-MICSRC ran exact `5bdfe501012ccba0cb8a4b4063f9b5386c49a563` on a
13-inch M4 MacBook Air (J713) with saved edge kernel `669c36d9` and no
reboot. The trial recorded counts and route information. It kept no
audio.

| Case | Result |
| --- | --- |
| Main microphone in the normal desktop session | PipeWire selected `sgv2.mic.j713`, the array PCM ran, and capture completed with 233 buffers and exit 0. |
| Main microphone with no PipeWire session | The direct array PCM fallback captured 500 buffers and exited 0. |
| Low-power microphone on the saved kernel | The known-gap message and exit 2 matched the kernel's available inputs. |
| Main microphone immediately after a user audio service restart | PipeWire resolved `sgv2.mic.j713` and captured 139 buffers with exit 0. Both audio services and the speaker and microphone graph returned. No units failed. |

A separate read-only test on K114s resolved the existing main microphone
node in 0.02 s even though it lacked `api.alsa.pcm.id`. Read-only lookup
also resolved the standard microphone node on J616s, J615, J413 and
J700. The live capture results above apply to J713.

[Exact live and read-only hardware receipts](https://github.com/aurora-silicon/aurora-diag/pull/35#issuecomment-7513724762)
