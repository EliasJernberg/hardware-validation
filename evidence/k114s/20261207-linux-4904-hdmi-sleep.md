# Linux #4904 HDMI deep sleep on K114s

- Target: K114s, 14-inch MacBook Pro, T6050, firmware 27.2 and Stage 2 b19 as reported.
- Revision scope: PR head at intake `88a7cc9a41c84c9f9840a41337545e046cb58b95`. The reporter identifies the fix and companion #4708 DTB changes. The installed kernel SHA is unspecified.
- Results: Without the fix, all three firmware sleep attempts with fixed HDMI enabled reset. Omitting the HDMI DT include yielded three successful control sleeps. The fixed HDMI configuration completed six deep-sleep cycles with the same boot ID. Wake sources included RTC, lid, keyboard and trackpad.
- HDMI: Post-wake hotplug trained at 3840x2160 at 60 Hz with audio. An active HDMI display triggered the expected firmware sleep refusal and retained output. Subsequent unplugged sleep resumed successfully.
- Scope: Reported K114s comparison with the specified companion DTB. Exact kernel SHA and other board families are outside this receipt.
- Source: https://github.com/aurora-silicon/linux/pull/4904
