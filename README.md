# Hi, I'm XiQing 👋

I build **MiBee Eye** — an open, self-hosted camera family: lightweight camera
services for single-board computers and PCs, plus the GB/T 28181 / ONVIF
protocol libraries that power them.

- 🔭 Focus: streaming protocols (GB/T 28181, ONVIF, RTSP/RTMP/RTP), Rust & Go systems programming, self-hosting
- 🐝 Same product, sibling implementations — Rust and Go editions maintained side by side

## MiBee Eye — camera services

| Repo | What it is |
|------|------------|
| [mibee-eye-rs](https://github.com/xiqing85/mibee-eye-rs) | Rust camera service — V4L2 capture, hardware or software H.264 encoding, GB28181 + ONVIF device roles |
| [mibee-eye-go](https://github.com/xiqing85/mibee-eye-go) | Go camera service — same mission, pure-Go V4L2 layer, ffmpeg fallback |
| [mibee-eye-notebook](https://github.com/xiqing85/mibee-eye-notebook) | PC-local webcam & microphone capture agent (Rust workspace, TLS web UI) |
| [mibee-eye-webui](https://github.com/xiqing85/mibee-eye-webui) | Unified web frontend + API spec shared by all devices — zero-build ES modules |

## Protocol libraries

| Repo | What it is |
|------|------------|
| [gb28181-rs](https://github.com/mickeyzzc/gb28181-rs) | GB/T 28181-2022 device-side stack for Rust (SIP, MANSCDP, GB35114 auth) |
| [gb28181-go](https://github.com/mickeyzzc/gb28181-go) | GB/T 28181 device & platform toolkit for Go |
| [onvif-rs](https://github.com/mickeyzzc/onvif-rs) | ONVIF device-side services for Rust (WS-Discovery, SOAP) |
| [onvif-go](https://github.com/mickeyzzc/onvif-go) | ONVIF client + server for Go |

All Apache-2.0. Wire formats are pinned by golden tests, and the product repos
consume the libraries — protocol fixes land in the library first, then bump
the dependency pin.
