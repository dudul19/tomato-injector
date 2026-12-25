<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/wordmark-dark.svg">
    <img src="images/wordmark.svg" alt="Tomato Injector" width="300">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/dudul19/tomato-injector/releases/latest"><img src="https://img.shields.io/github/v/release/dudul19/tomato-injector?color=ec185d" alt="release"></a>
  <img src="https://img.shields.io/badge/Android-7.0%2B-555" alt="Android 7.0+">
  <img src="https://img.shields.io/badge/arch-arm64%20%2F%20armv7-555" alt="arm64 / armv7">
  <a href="https://tomatosc.my.id"><img src="https://img.shields.io/badge/website-tomatosc.my.id-695aa6" alt="website"></a>
</p>

# Tomato Injector

A small VPN client for Android with SSH, Xray (VLESS, VMess, Trojan), OpenVPN,
ZiVPN and SlowDNS. It runs the whole device through the tunnel, needs no root and
the APK is about 4 MB.

This repository is a showcase. It has the documentation, screenshots and release
APKs, but not the source code.

## Download

Get the APK from [Releases](https://github.com/dudul19/tomato-injector/releases/latest):

- `arm64-v8a` for most phones from the last few years
- `armeabi-v7a` for older 32-bit phones

Google Play Protect may warn because the app is not from the Play Store. Tap
**More details** › **Install anyway**.

## Protocols

| | |
|---|---|
| SSH | Direct, HTTP payload, SSL / SNI, payload + SSL, remote proxy |
| Xray | VLESS, VMess, Trojan |
| Xray transport | WebSocket, HTTPUpgrade, gRPC, XHTTP, TCP, with or without TLS |
| OpenVPN | TCP, UDP, SSL / SNI, WebSocket, WebSocket + TLS, with payload and remote proxy |
| ZiVPN | UDP (Hysteria2), server, port and password |
| SlowDNS | For SSH and Xray, with a choice of DNS record type and resolver |

SSH works with old and new servers: modern key exchange and ciphers first, older
ones as a fallback. UDP goes through UDPGW.

## Features

- Payload editor with the usual tokens (`[host]`, `[crlf]`, `[bug]` and more).
- Import from an `ssh://`, `vless://`, `vmess://`, `trojan://` or `zivpn://` link,
  a QR code or an `.ovpn` file; share an account as a link. Backup & restore moves
  all configs to another phone.
- Change IP: airplane mode on and off with root, Shizuku, the assistant role or by
  hand, on a schedule or after failed connects, until the IP is in your ranges.
- Ads block: DNS lists (StevenBlack, AdAway, Peter Lowe, OISD big, Tomato extra),
  updated every 3 days, with allowed sites. Lists stay in memory only while the
  VPN runs.
- Account info from Tomato servers: usage, IP limit and days left.
- Backup and restore of all configs and settings.
- Save edits to the loaded config with Save; duplicate a config from its menu.
- Several saved configs, switched from the top bar.
- Reconnects by itself when the connection or the network drops.
- Tethering: share the VPN with a hotspot through a built-in proxy (no root) or
  route the whole hotspot through the tunnel (root).
- Split tunnel: pick apps that skip the VPN, or the only apps that use it.
- Side menu for configs, tethering, split tunnel, log and settings.
- Checks GitHub once a day and shows when a new version is out.
- Shows the phone's local IP and operator in the log when the app opens.
- Dark and light theme.

## Preview

<p align="center">
  <img src="images/connected.png" width="240" alt="Connected">
  <img src="images/log.png" width="240" alt="Log">
</p>

## Support

If the app helps you, you can support the work on
[Saweria](https://saweria.co/dudulrealnofek).

## Credits

Made by [@dudulrealnofek](https://t.me/dudulrealnofek). Group: [@tfnuklir](https://t.me/tfnuklir).

Thanks to:

- [JSch](https://github.com/mwiede/jsch) (mwiede) for SSH
- [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel) (heiher) for the TUN layer
- [David Fifield](https://www.bamsoftware.com/software/dnstt/) for dnstt (SlowDNS)
- [Xray-core](https://github.com/XTLS/Xray-core) (XTLS) for the VLESS, VMess and Trojan protocols
- [Hysteria](https://github.com/apernet/hysteria) (apernet) for ZiVPN
- [OpenVPN](https://openvpn.net) for the OpenVPN protocol
- [Shizuku](https://github.com/RikkaApps/Shizuku) (RikkaApps) for Change IP without root

## Guide and policies

- [Guide](docs/GUIDE.md) · [Panduan (Bahasa Indonesia)](docs/GUIDE.id.md)
- [Privacy policy](PRIVACY.md)
- [Terms of use](TERMS.md)
- [Open-source licenses](LICENSES.md)

## License

The app is free to use. The source code is not published. All rights reserved.
Open-source parts keep their own licenses, listed in [LICENSES.md](LICENSES.md).
