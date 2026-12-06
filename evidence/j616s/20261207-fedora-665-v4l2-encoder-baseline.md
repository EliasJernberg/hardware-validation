# Fedora Aurora #665 V4L2 encoder timestamp baseline on j616s

- Result: Before applying the PR, the reporter observed duplicate PTS and non-monotonic DTS when encoding H.264 High with the default B-frame settings through v4l2h264enc, h264parse and mp4mux.
- Scope: pre-fix baseline observation. The report does not name a booted kernel revision or give patched Fedora RPM results.
- Source: https://github.com/aurora-silicon/fedora-aurora/pull/665
