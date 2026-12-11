[🇷🇺 Русский](README.md) | [🇬🇧 English](README.en.md)

# VLESS Reality & XHTTP (SplitHTTP) Setup Guide — 2026

Practical architecture and client guide for running **Xray-core** (`VLESS + XTLS-Reality` and CDN-backed `XHTTP`) across Wi-Fi and restricted mobile LTE/4G networks on iOS, Android, Windows, macOS, and Linux.

## Protocol Selection Matrix

| Network Environment | Recommended Transport | Best For |
|---|---|---|
| **Home Wi-Fi / Fiber** | **VLESS Reality (TCP / Vision)** | Full bandwidth, low latency, 4K streaming, gaming, AI IDEs |
| **Restricted LTE / Mobile DPI** | **VLESS XHTTP over HTTP CDN** | Bypassing strict UDP/QUIC drops and mobile allowlist filtering |
| **Daily Mixed Usage** | **Auto-switching Subscription** | Automatic least-ping selection & split tunneling |

## Deep Technical Breakdowns
- [Fixing Xray XHTTP CDN Streaming Errors (405/413/502) & iOS 50MB NetworkExtension OOM (DEV.to)](https://dev.to/drumvpn/fixing-xray-xhttp-cdn-streaming-errors-405413502-and-ios-50mb-networkextension-oom-521o)
- [VLESS Reality Architecture & Automated Setup](https://drumvpn.online/vless-reality)
- [LTE Allowlist & Mobile DPI Bypass Notes](https://drumvpn.online/obhod-belyh-spiskov)
- [VLESS Reality vs. WireGuard vs. OpenVPN Comparison](https://drumvpn.online/sravnenie-vless-wireguard-openvpn)

## Supported Clients
- **iOS:** Happ, Incy, Streisand (tuned to stay below the 50 MB iOS Jetsam `NetworkExtension` memory limit)
- **Android:** Happ, v2rayNG, Hiddify
- **Windows / macOS / Linux:** v2rayN, Hiddify, Happ (TUN mode + `.ru` / banking split-tunneling)

## Managed Multi-Location Cluster
If you prefer ready-to-import auto-switching subscriptions instead of self-hosting VPS nodes, check **[drumVPN](https://drumvpn.online/)**:
- 3-day free test (no credit card required) via [@drumvpnbot](https://t.me/drumvpnbot)
- Up to 3 devices per subscription key (iOS, Android, Desktop)
- Guides for [remote work & AI tools](https://drumvpn.online/vpn-dlya-raboty), [low-ping gaming](https://drumvpn.online/vpn-dlya-igr), and [free 3-day trial](https://drumvpn.online/besplatnyi-vpn-test)
