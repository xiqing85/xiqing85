# Hi, I'm XiQing 🐝

I am the **Bee** in Mi&Bee — the handle `xiqing85` carries both my name
(XiQing) and the bee I'm named after. I build **MiBee Eye** (蜂眼, "the
bee's eye"): an open, self-hosted camera family — lightweight camera
services for single-board computers and PCs — plus the GB/T 28181 / ONVIF
protocol libraries that power them.

- 🔭 Focus: streaming protocols (GB/T 28181, ONVIF, RTSP/RTMP/RTP), Rust & Go systems programming, self-hosting
- 🐝 Same product, sibling implementations — Rust and Go editions maintained side by side, one shared web UI and API spec across every device
- 📐 Protocol-first: wire formats are pinned by golden tests, and the products consume the protocol libraries — never the other way round

## MiBee Eye — camera services

| Repo | What it is |
|------|------------|
| [mibee-eye-rs](https://github.com/xiqing85/mibee-eye-rs) | Rust camera service — V4L2 capture, hardware or software H.264 encoding, GB28181 + ONVIF device roles |
| [mibee-eye-go](https://github.com/xiqing85/mibee-eye-go) | Go camera service — same mission, pure-Go V4L2 layer, ffmpeg fallback |
| [mibee-eye-hub](https://github.com/xiqing85/mibee-eye-hub) | PC-local webcam & microphone capture agent (Rust workspace, TLS-gated web UI; binary keeps the historical name `mibee-eye`) |
| [mibee-eye-thermal](https://github.com/xiqing85/mibee-eye-thermal) | Thermal imaging camera — MLX90640 32×24 far-infrared array to GB28181/RTSP/Web (pre-alpha) |
| [mibee-eye-webui](https://github.com/xiqing85/mibee-eye-webui) | Unified web frontend + API spec shared by all devices — zero-build ES modules |

## Protocol libraries

| Repo | What it is |
|------|------------|
| [gb28181-rs](https://github.com/mickeyzzc/gb28181-rs) | GB/T 28181-2022 device-side stack for Rust (SIP, MANSCDP, GB35114 auth) |
| [gb28181-go](https://github.com/mickeyzzc/gb28181-go) | GB/T 28181 device & platform toolkit for Go |
| [onvif-rs](https://github.com/mickeyzzc/onvif-rs) | ONVIF device-side services for Rust (WS-Discovery, SOAP) |
| [onvif-go](https://github.com/mickeyzzc/onvif-go) | ONVIF client + server for Go |

The MiBee Eye family is Apache-2.0; the protocol libraries are MIT — see each
repo. Wire formats are pinned by golden tests, and the product repos
consume the libraries — protocol fixes land in the library first, then bump
the dependency pin.
