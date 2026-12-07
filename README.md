# Tanoshi for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/faldez/tanoshi
- Image: `faldez/tanoshi:0.30.0`
- Container port: 80
- Real NAS evidence: `publish/extra100-tanoshi-runtime-20261203.json`
- ARM64 runtime evidence: `publish/extra100-tanoshi-runtime-arm64-20261204-tunnel.json`
- ARM64 screenshot: `precheck-screenshots/extra100/tanoshi/arm64/runtime-tunnel.png`
- The ARM evidence uses an SSH local forward to the NAS container because direct Windows access to this port is rewritten to HTTP 404 by the NAS network layer; the service itself returns HTTP 200 locally.
- Submission status: offline_only_not_submitted
- Feedback: please open a GitHub Issue with the app version, architecture, logs, and reproduction steps.
- App IDs: `tanoshi-extra-tnas`, `tanoshi-extra-tnas-arm64`
- Package version: `1.0.0`
