# Tomato Injector Guide

**English** · [Bahasa Indonesia](GUIDE.id.md)

Covers every feature up to **version 1.4.0**.

## Contents

1. [What it is](#1-what-it-is)
2. [Requirements and install](#2-requirements-and-install)
3. [Quick start](#3-quick-start)
4. [Home screen](#4-home-screen)
5. [SSH](#5-ssh)
6. [Xray](#6-xray)
7. [SlowDNS](#7-slowdns)
8. [Payload tokens](#8-payload-tokens)
9. [Configs](#9-configs)
10. [Side menu](#10-side-menu)
11. [Tethering](#11-tethering)
12. [Split tunnel](#12-split-tunnel)
13. [Settings](#13-settings)
14. [Log](#14-log)
15. [About and updates](#15-about-and-updates)
16. [Common problems](#16-common-problems)

---

## 1. What it is

An Android VPN client. Every app on the phone goes through the tunnel; no root needed.

- **SSH**: Direct, Payload, SSL/SNI, WebSocket, and SlowDNS.
- **Xray**: VLESS, VMess and Trojan over TCP, WebSocket, HTTPUpgrade, gRPC or XHTTP, with TLS, payload or SlowDNS.

## 2. Requirements and install

- Android **7.0 or newer**.
- Download the APK for your phone from **Releases**:
  - `arm64-v8a` for most phones from the last few years.
  - `armeabi-v7a` for older 32-bit phones.
- Open the APK and allow installs from your browser or file manager when Android asks.
- On the first connect, Android asks to allow the VPN. Tap **OK**.

## 3. Quick start

1. Get an account from your server (SSH account, or a `vless://`, `vmess://`, `trojan://` link).
2. A link: tap **☰ › Import › Paste a link or config**. An SSH account: tap **SSH account** and type `host:port@user:pass`.
3. Fill the rows your account needs (bug host, payload, SNI or SlowDNS).
4. Tap **Connect**. The bottom bar shows **Connected** and the time.

## 4. Home screen

- **☰** (top left): opens the side menu. A swipe from the left edge does the same.
- **Config name** (top): the loaded config. Tap it to open **Configs**.
- **Log button** (top right) or a swipe to the left: opens the log.
- **List**: every setting of the config, one row each. Tap a row to change it. Rows that do not apply are grey with the reason.
- **Bottom bar**: status, then **Connect** or **Stop**.

While connected the list is locked. Stop the VPN to change it.

Edits are not saved by themselves: tap **Save** in the side menu to keep them in the loaded config (it shows **Not saved** while there are changes).

## 5. SSH

| Row | What to fill |
|---|---|
| **SSH account** | `host:port@user:pass`. With SlowDNS on, only `user:pass`. **Paste from clipboard** fills it. |
| **Bug host** | Host written into the payload as `[bug]`, and the SNI when SNI is empty. |
| **Payload** | Request sent before SSH. Switch **Use payload** on, then write it or pick a template: **WebSocket**, **WS + TLS**, **CONNECT**. |
| **User-Agent** | Fills `[ua]`: Chrome, Firefox, okhttp or your own. |
| **SSL / SNI** | Wraps the connection in TLS. Empty SNI uses the bug host. |
| **Remote proxy** | Optional `host:port`. The payload goes to this proxy instead of the server. |
| **SlowDNS** | Tunnel through DNS queries. See [SlowDNS](#7-slowdns). |

Common setups:

- **Direct**: account only.
- **Payload (WebSocket)**: payload on, WebSocket template, bug host.
- **SSL/SNI**: SSL on, SNI = bug host, payload off.
- **Payload + SSL**: both on.
- **SlowDNS**: SlowDNS on, `user:pass`, nameserver and public key.

UDP (games, calls) uses the server's UDPGW, set in [Settings](#13-settings).

## 6. Xray

Importing a link fills every row. You can also fill them by hand:

| Row | What to fill |
|---|---|
| **Type** | VLESS, VMess or Trojan. |
| **Address** | Server domain or IP. Not needed over SlowDNS. |
| **Port** | 1 to 65535. |
| **UUID / Password** | UUID for VLESS and VMess, password for Trojan. |
| **Transport** | TCP, WebSocket, HTTPUpgrade, gRPC or XHTTP. Must match the server. |
| **Path** | WebSocket, HTTPUpgrade and XHTTP path. |
| **Host header** | Optional. Empty uses the SNI or the address. |
| **Mode** | XHTTP only: Auto, packet-up, stream-one. |
| **Service name** | gRPC only. |
| **Security** | None or TLS. |
| **SNI** | TLS server name, usually the bug host. |
| **Allow insecure** | On skips the certificate check. Bug hosts need it on. |
| **Payload** | WebSocket and HTTPUpgrade only: payload, bug host, User-Agent and remote proxy, like SSH. |
| **SlowDNS** | Xray through DNS queries. Transport must be WebSocket, HTTPUpgrade or XHTTP. |

## 7. SlowDNS

Turn **SlowDNS** on, then fill:

| Row | What it does |
|---|---|
| **Nameserver** | NS domain of the server, for example `ns-sg1.example.com`. |
| **Public key** | 64 hex characters from the server. |
| **Record type** | **Automatic** tries TXT, NULL, CNAME, HTTPS, SVCB, DNSKEY and keeps the fastest. The last type that worked is tried first next time. A and AAAA are slow. |
| **EDNS0 size** | 512 to 4096, default 1400. Lower it if the DNS drops big answers. |
| **KCP window** | 128 to 4096, default 512. Higher can be faster on a good line. |
| **Sessions** | Xray only: 1 to 4 parallel sessions. |
| **KCP mode** | **Fast** (default) resends lost packets sooner. **Normal** sends fewer queries. |
| **UDP sockets** | 1 is steady. 2, 4 or 8 can be faster on some operators. |
| **Extra polls** | 0 to 4, default 1. More polls pull data faster but send more queries. |
| **DNS resolver** | **Auto** uses the phone's operator DNS. Or 1.1.1.1, 8.8.8.8, DoH Cloudflare, DoT Google, or your own. |

SSL/SNI and payload are off while SlowDNS is on.

## 8. Payload tokens

| Token | Becomes |
|---|---|
| `[crlf]` `[cr]` `[lf]` | line breaks |
| `[bug]` `[sni]` | bug host |
| `[host]` `[port]` `[host_port]` | server host, port, both |
| `[proxy]` | remote proxy |
| `[ua]` | User-Agent |
| `[ws_key]` | random WebSocket key |
| `[split]` | send what came before as its own packet, wait 200 ms |
| `[delay]` | same, wait 1.5 s |
| `[instant_split]` | same, no wait |
| `[rotate=a;b;c]` | next value on every connect |
| `[random=a;b;c]` | random value on every connect |

`[crlf*2]` repeats a token. Extra HTTP replies from the bug host before the tunnel are skipped by themselves.

## 9. Configs

A config is everything on Home: account, payload, SNI, SlowDNS and the rest.

- **Configs** (side menu or the config name on top): tap one to load it. **⋮** on a config: **Rename**, **Duplicate**, **Delete**. The share icon shares it.
- **Save** (side menu): keeps your changes in the loaded config.
- **Save as new config** (side menu): a copy under a new name; the loaded config stays as it was. If the name exists, the button turns into **Replace**. **Save SSH password** off leaves the password out.
- **Import** (side menu), three ways:
  - **Paste a link or config**: `ssh://`, `vless://`, `vmess://`, `trojan://` or `zivpn://`.
  - **Scan a QR code** with the camera.
  - **Open a file**: an `.ovpn` file or a backup from Files or Download.
- Opening an `ssh://`, `vless://`, `vmess://` or `trojan://` link from another app (Telegram, browser) imports it too. Every import becomes a new config.
- **Share config** (side menu):
  - **Copy link**: account only, as `ssh://`, `vless://`, `vmess://`, `trojan://` or `zivpn://`. OpenVPN, and SSH over SlowDNS without a server host, have no link.
  - To move whole configs, use **Backup & restore**.
  - **Include password** (SSH): off makes others type their own.
- A link that needs a newer app version shows **Can't open this config** with **Get update**.
- Configs can't be loaded, imported or saved as new while connected.

## 10. Side menu

| Group | Items |
|---|---|
| Top | App version, loaded config, and status while connected. |
| **Config** | Configs, Save, Save as new config, Import, Share config. |
| **Network** | Tethering (shows Off, Proxy or Root), Split tunnel (shows Off or the number of apps). |
| **App** | Log, Settings, About. |

Close it with a swipe to the left, Back, or a tap on the dark area.

## 11. Tethering

Shares the tunnel with devices on your hotspot, USB or Bluetooth tethering. Turns on within a few seconds while connected.

| Mode | How it works |
|---|---|
| **Off** | Other devices go direct, not through the tunnel. |
| **Proxy (no root)** | On the other device set the Wi-Fi proxy to **Manual** with the address shown under **Your hotspot** (for example host `192.168.43.1`, port `8080`). HTTP and SOCKS5 both work on this port. |
| **Root** | Needs root. The other device needs no setup. |

**Proxy port**: 1024 to 65535, default 8080.

## 12. Split tunnel

Choose apps that do not go through the VPN.

- **Checked apps skip the VPN** (default): checked apps go direct, everything else through the tunnel. Good for banking apps that refuse VPNs.
- **Only checked apps use the VPN**: only checked apps go through the tunnel. With no app checked, every app uses the VPN.
- **Search apps** filters by name or package. **Show system apps** lists system apps too. Checked apps are always listed first.
- Changes made while connected apply after **Reconnect** in the bottom bar.
- Only apps with a launcher icon are listed. Tomato Injector itself always stays outside the VPN.

## 13. Settings

| Row | What it does |
|---|---|
| **Ping check** | Every 10, 30 or 60 s, or off. Two failed pings in a row start a reconnect. |
| **Ping target** | HTTP address for the ping. Default `cp.cloudflare.com/generate_204`. |
| **DNS for apps** | DNS used by apps. **Automatic** asks the DNS of your SIM or Wi-Fi directly (outside the tunnel) and falls back to 1.1.1.1. 1.1.1.1 (default), 8.8.8.8 or your own go through the tunnel. |
| **UDPGW** | SSH only. Server UDPGW port, default `7300`. 0 turns UDP off. |
| **MTU** | 1500, 4000 or 8500 (default). |
| **Theme** | Dark or Light. |

Changes apply on the next connect.

## 14. Log

Open it with the log button or a swipe to the left. It shows every step: connecting, payload replies, SlowDNS record type, public IP and ping.

- **Copy**: copies the whole log, for reports.
- **Clear**: empties it.

## 15. About and updates

- **Version**: the installed version and update state. Tap it to check now. When a new version is out, it shows **x.y.z available**; tap to open Releases.
- The app checks GitHub once a day. A banner on Home shows a new version: **Download** opens Releases, **×** hides that version.
- **What's new**: release notes. **Guide**: this page.
- **Privacy policy**, **Terms of use**, **Licenses**.
- **Support**: Telegram group.

## 16. Common problems

| Problem | What to check |
|---|---|
| Stuck on **Connecting…** | Open the log. Check host, port and password. With payload, try another template or bug host. |
| Connects, but no internet | Ping target reachable? Try another **DNS for apps**, for example **Automatic**. For SSH, check the UDPGW port with your server. |
| SlowDNS slow or stuck | Try another **Record type** or **DNS resolver**, lower **EDNS0 size**, try 2 or 4 **UDP sockets**. |
| Xray: no reply | Transport, path and Host header must match the server. With a bug host keep **Allow insecure** on. |
| Banking app refuses to open | Add it to [Split tunnel](#12-split-tunnel). |
| Hotspot devices have no internet | Tethering **Proxy** needs the proxy set on the other device; **Root** needs root. |
| Can't edit rows | Stop the VPN first; the list is locked while connected. |
