# Linux #4904 HDMI deep sleep on K114s

- Target: K114s, 14-inch MacBook Pro, T6050, firmware 27.2 and Stage 2 b19 as reported.
- Revision scope: The updated PR description identifies `88a7cc9a41c84c9f9840a41337545e046cb58b95` with companion #4708 DTB changes for the live sleep and HDMI results. It separately reports module compilation and checkpatch for replacement `0c77ad7beb875ecbdfdd8691ae0e23e8cfd74bec`. A full K114s reboot/test of that replacement remains outstanding.
- Results: Without the fix, all three firmware sleep attempts with fixed HDMI enabled reset. Omitting the HDMI DT include yielded three successful control sleeps. The fixed HDMI configuration completed six deep-sleep cycles with the same boot ID. Wake sources included RTC, lid, keyboard and trackpad.
- HDMI: Post-wake hotplug trained at 3840x2160 at 60 Hz with audio. An active HDMI display triggered the expected firmware sleep refusal and retained output. Subsequent unplugged sleep resumed successfully.
- Scope: Reported K114s comparison with the specified companion DTB. The live test covers the earlier kernel and companion DTB. Direct fault injection of the rollback path and other board families remain outside this receipt.
- Source: https://github.com/aurora-silicon/linux/pull/4904
