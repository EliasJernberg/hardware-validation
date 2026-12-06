# J413 radio and display resume control

[Hardware report](https://github.com/aurora-silicon/linux/pull/4886#issuecomment-7462071744)

The report identifies Linux #4886 head 2da6966bd3612ec580c27303b7d50e507ae45a6e.
All three deep suspend cycles resumed, with Wi-Fi and Bluetooth
firmware recovery completing without reprobe stalls. The reported
Vulkan compute and camera controls also passed before and after sleep.
Host Wi-Fi and Bluetooth suites passed. J413 is a non-T6041 control;
it does not exercise the T6041 dark re-entry failure path.
