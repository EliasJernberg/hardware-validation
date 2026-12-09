# Linux #5295 capture privacy v2: colour stage and main merge on J700

On a one-shot trial boot of J700 (Neo) with a fleet-config kernel of
https://github.com/aurora-silicon/linux/pull/5295 after main was merged into
it (kit `47fc4bc9`, strict mode), the GNOME row passed as before: camera, main
microphone, low-power microphone and mixed captures admitted, style switch
while capturing with no uncovered frame, panel-off revoke, dark reopen refused,
capture after relight.

Colour stage: with the display manager stopped, a small DRM-master client set
the colour matrix (CTM) of the built-in panel's CRTC. With no matrix the camera
was admitted. With an all-zero matrix a camera open was refused, and the
kernel logged that the indicator was hidden by the colour matrix. A warm
night-light matrix (red 1.0, green 0.85, blue 0.6) admitted the camera.
Setting the all-zero matrix while the camera streamed revoked the stream.
After the matrix was cleared the camera was admitted again. The uncovered
counter rose by 2 (the refused admission and the revoke), and the boot logged
no kernel warning.

The Mac returned to its saved default, byte-identical. No camera frames or
microphone samples were kept.

[Draft pull request](https://github.com/aurora-silicon/linux/pull/5295)
