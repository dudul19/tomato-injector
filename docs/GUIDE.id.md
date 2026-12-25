# Panduan Tomato Injector

[English](GUIDE.md) · **Bahasa Indonesia**

Semua fitur sampai **versi 1.4.0**. Nama menu ditulis dalam bahasa Inggris seperti di aplikasi.

## Daftar isi

1. [Apa itu](#1-apa-itu)
2. [Kebutuhan dan instalasi](#2-kebutuhan-dan-instalasi)
3. [Mulai cepat](#3-mulai-cepat)
4. [Layar Home](#4-layar-home)
5. [SSH](#5-ssh)
6. [Xray](#6-xray)
7. [SlowDNS](#7-slowdns)
8. [Tag payload](#8-tag-payload)
9. [Config](#9-config)
10. [Menu samping](#10-menu-samping)
11. [Tethering](#11-tethering)
12. [Split tunnel](#12-split-tunnel)
13. [Settings](#13-settings)
14. [Log](#14-log)
15. [About dan update](#15-about-dan-update)
16. [Masalah umum](#16-masalah-umum)

---

## 1. Apa itu

Aplikasi VPN untuk Android. Semua aplikasi di HP lewat tunnel, tanpa root.

- **SSH**: Direct, Payload, SSL/SNI, WebSocket, dan SlowDNS.
- **Xray**: VLESS, VMess, dan Trojan lewat TCP, WebSocket, HTTPUpgrade, gRPC, atau XHTTP, dengan TLS, payload, atau SlowDNS.

## 2. Kebutuhan dan instalasi

- Android **7.0 atau lebih baru**.
- Unduh APK yang sesuai dari **Releases**:
  - `arm64-v8a` untuk kebanyakan HP beberapa tahun terakhir.
  - `armeabi-v7a` untuk HP lama 32-bit.
- Buka file APK, lalu izinkan instalasi dari browser atau file manager kalau Android meminta.
- Saat pertama kali connect, Android meminta izin VPN. Tap **OK**.

## 3. Mulai cepat

1. Ambil akun dari server (akun SSH, atau link `vless://`, `vmess://`, `trojan://`).
2. Kalau berupa link: tap **☰ › Import › Paste a link or config**. Kalau akun SSH: tap **SSH account** dan isi `host:port@user:pass`.
3. Isi baris yang dibutuhkan akun (bug host, payload, SNI, atau SlowDNS).
4. Tap **Connect**. Bar bawah menampilkan **Connected** dan lama tersambung.

## 4. Layar Home

- **☰** (kiri atas): membuka menu samping. Geser dari tepi kiri layar juga bisa.
- **Nama config** (atas): config yang sedang dipakai. Tap untuk membuka **Configs**.
- **Tombol log** (kanan atas) atau geser ke kiri: membuka log.
- **Daftar**: semua pengaturan config, satu baris per pengaturan. Tap baris untuk mengubahnya. Baris yang tidak berlaku berwarna abu-abu beserta alasannya.
- **Bar bawah**: status, lalu tombol **Connect** atau **Stop**.

Saat tersambung, daftar dikunci. Stop VPN dulu untuk mengubahnya.

Perubahan tidak tersimpan otomatis: tekan **Save** di menu samping untuk menyimpannya ke config yang sedang dipakai (tertulis **Not saved** selama ada perubahan).

## 5. SSH

| Baris | Isi |
|---|---|
| **SSH account** | `host:port@user:pass`. Kalau SlowDNS aktif, cukup `user:pass`. **Paste from clipboard** mengisi dari clipboard. |
| **Bug host** | Host yang masuk ke payload sebagai `[bug]`, juga dipakai sebagai SNI kalau SNI kosong. |
| **Payload** | Request yang dikirim sebelum SSH. Nyalakan **Use payload**, lalu tulis sendiri atau pilih template: **WebSocket**, **WS + TLS**, **CONNECT**. |
| **User-Agent** | Mengisi `[ua]`: Chrome, Firefox, okhttp, atau buatan sendiri. |
| **SSL / SNI** | Membungkus koneksi dengan TLS. SNI kosong memakai bug host. |
| **Remote proxy** | Opsional, `host:port`. Payload dikirim ke proxy ini, bukan langsung ke server. |
| **SlowDNS** | Tunnel lewat query DNS. Lihat [SlowDNS](#7-slowdns). |

Susunan yang umum:

- **Direct**: akun saja.
- **Payload (WebSocket)**: payload aktif, template WebSocket, bug host.
- **SSL/SNI**: SSL aktif, SNI = bug host, payload mati.
- **Payload + SSL**: keduanya aktif.
- **SlowDNS**: SlowDNS aktif, `user:pass`, nameserver, dan public key.

UDP (game, telepon) memakai UDPGW server, diatur di [Settings](#13-settings).

## 6. Xray

Import link langsung mengisi semua baris. Bisa juga diisi manual:

| Baris | Isi |
|---|---|
| **Type** | VLESS, VMess, atau Trojan. |
| **Address** | Domain atau IP server. Tidak perlu kalau lewat SlowDNS. |
| **Port** | 1 sampai 65535. |
| **UUID / Password** | UUID untuk VLESS dan VMess, password untuk Trojan. |
| **Transport** | TCP, WebSocket, HTTPUpgrade, gRPC, atau XHTTP. Harus sama dengan server. |
| **Path** | Path untuk WebSocket, HTTPUpgrade, dan XHTTP. |
| **Host header** | Opsional. Kosong berarti memakai SNI atau address. |
| **Mode** | Khusus XHTTP: Auto, packet-up, stream-one. |
| **Service name** | Khusus gRPC. |
| **Security** | None atau TLS. |
| **SNI** | Nama server TLS, biasanya bug host. |
| **Allow insecure** | On melewati cek sertifikat. Bug host butuh ini dalam keadaan On. |
| **Payload** | Khusus WebSocket dan HTTPUpgrade: payload, bug host, User-Agent, dan remote proxy, sama seperti SSH. |
| **SlowDNS** | Xray lewat query DNS. Transport harus WebSocket, HTTPUpgrade, atau XHTTP. |

## 7. SlowDNS

Nyalakan **SlowDNS**, lalu isi:

| Baris | Fungsi |
|---|---|
| **Nameserver** | Domain NS server, misalnya `ns-sg1.example.com`. |
| **Public key** | 64 karakter hex dari server. |
| **Record type** | **Automatic** mencoba TXT, NULL, CNAME, HTTPS, SVCB, DNSKEY lalu memakai yang tercepat. Tipe terakhir yang berhasil dicoba lebih dulu di koneksi berikutnya. A dan AAAA lambat. |
| **EDNS0 size** | 512 sampai 4096, default 1400. Turunkan kalau DNS membuang jawaban besar. |
| **KCP window** | 128 sampai 4096, default 512. Lebih besar bisa lebih cepat di jaringan yang bagus. |
| **Sessions** | Khusus Xray: 1 sampai 4 sesi paralel. |
| **KCP mode** | **Fast** (default) mengirim ulang paket hilang lebih cepat. **Normal** mengirim lebih sedikit query. |
| **UDP sockets** | 1 paling stabil. 2, 4, atau 8 bisa lebih cepat di sebagian operator. |
| **Extra polls** | 0 sampai 4, default 1. Lebih banyak poll menarik data lebih cepat, tapi query lebih banyak. |
| **DNS resolver** | **Auto** memakai DNS operator di HP. Bisa juga 1.1.1.1, 8.8.8.8, DoH Cloudflare, DoT Google, atau isi sendiri. |

SSL/SNI dan payload mati selama SlowDNS aktif.

## 8. Tag payload

| Tag | Diganti menjadi |
|---|---|
| `[crlf]` `[cr]` `[lf]` | baris baru |
| `[bug]` `[sni]` | bug host |
| `[host]` `[port]` `[host_port]` | host server, port, keduanya |
| `[proxy]` | remote proxy |
| `[ua]` | User-Agent |
| `[ws_key]` | kunci WebSocket acak |
| `[split]` | bagian sebelumnya dikirim sebagai paket sendiri, tunggu 200 ms |
| `[delay]` | sama, tunggu 1,5 detik |
| `[instant_split]` | sama, tanpa tunggu |
| `[rotate=a;b;c]` | nilai berikutnya di setiap connect |
| `[random=a;b;c]` | nilai acak di setiap connect |

`[crlf*2]` mengulang tag. Balasan HTTP tambahan dari bug host sebelum tunnel otomatis dilewati.

## 9. Config

Config berisi semua yang ada di Home: akun, payload, SNI, SlowDNS, dan lainnya.

- **Configs** (menu samping atau nama config di atas): tap salah satu untuk memakainya. **⋮** di config: **Rename**, **Duplicate**, **Delete**. Ikon share untuk membagikannya.
- **Save** (menu samping): menyimpan perubahan ke config yang sedang dipakai.
- **Save as new config** (menu samping): salinan dengan nama baru; config yang sedang dipakai tetap seperti semula. Kalau nama sudah ada, tombolnya berubah jadi **Replace**. **Save SSH password** dimatikan berarti password tidak ikut disimpan.
- **Import** (menu samping), tiga cara:
  - **Paste a link or config**: `ssh://`, `vless://`, `vmess://`, `trojan://`, atau `zivpn://`.
  - **Scan a QR code** dengan kamera.
  - **Open a file**: file `.ovpn` atau backup dari Files atau Download.
- Membuka link `ssh://`, `vless://`, `vmess://`, atau `trojan://` dari aplikasi lain (Telegram, browser) juga langsung meng-import. Setiap import menjadi config baru.
- **Share config** (menu samping):
  - **Copy link**: akun saja, berupa `ssh://`, `vless://`, `vmess://`, `trojan://`, atau `zivpn://`. OpenVPN dan SSH lewat SlowDNS tanpa host server tidak punya link.
  - Untuk memindahkan seluruh config, pakai **Backup & restore**.
  - **Include password** (SSH): dimatikan berarti orang lain harus mengisi password sendiri.
- Link yang butuh versi aplikasi lebih baru menampilkan **Can't open this config** dengan tombol **Get update**.
- Selama tersambung, config tidak bisa diganti, di-import, atau disimpan sebagai config baru.

## 10. Menu samping

| Grup | Isi |
|---|---|
| Atas | Versi aplikasi, config yang dipakai, dan status saat tersambung. |
| **Config** | Configs, Save, Save as new config, Import, Share config. |
| **Network** | Tethering (menampilkan Off, Proxy, atau Root), Split tunnel (menampilkan Off atau jumlah aplikasi). |
| **App** | Log, Settings, About. |

Tutup dengan geser ke kiri, tombol Back, atau tap area gelap.

## 11. Tethering

Membagi tunnel ke perangkat yang tersambung lewat hotspot, USB, atau Bluetooth tethering. Aktif dalam beberapa detik setelah tersambung.

| Mode | Cara kerja |
|---|---|
| **Off** | Perangkat lain langsung ke internet, tidak lewat tunnel. |
| **Proxy (no root)** | Di perangkat lain, setel proxy Wi-Fi ke **Manual** dengan alamat di bawah **Your hotspot** (misalnya host `192.168.43.1`, port `8080`). HTTP dan SOCKS5 sama-sama jalan di port ini. |
| **Root** | Butuh root. Perangkat lain tidak perlu disetel apa pun. |

**Proxy port**: 1024 sampai 65535, default 8080.

## 12. Split tunnel

Memilih aplikasi yang tidak lewat VPN.

- **Checked apps skip the VPN** (default): aplikasi yang dicentang langsung ke internet, sisanya lewat tunnel. Cocok untuk aplikasi bank yang menolak VPN.
- **Only checked apps use the VPN**: hanya aplikasi yang dicentang yang lewat tunnel. Kalau tidak ada yang dicentang, semua aplikasi lewat VPN.
- **Search apps** mencari berdasarkan nama atau nama paket. **Show system apps** ikut menampilkan aplikasi sistem. Aplikasi yang dicentang selalu tampil paling atas.
- Perubahan saat tersambung baru berlaku setelah **Reconnect** di bar bawah.
- Yang tampil hanya aplikasi yang punya ikon di layar menu. Tomato Injector sendiri selalu di luar VPN.

## 13. Settings

| Baris | Fungsi |
|---|---|
| **Ping check** | Tiap 10, 30, atau 60 detik, atau mati. Dua ping gagal berturut-turut memicu reconnect. |
| **Ping target** | Alamat HTTP untuk ping. Default `cp.cloudflare.com/generate_204`. |
| **DNS for apps** | DNS untuk aplikasi. **Automatic** langsung bertanya ke DNS SIM atau Wi-Fi (di luar tunnel), cadangannya 1.1.1.1. 1.1.1.1 (default), 8.8.8.8, atau isi sendiri dikirim lewat tunnel. |
| **UDPGW** | Khusus SSH. Port UDPGW server, default `7300`. 0 mematikan UDP. |
| **MTU** | 1500, 4000, atau 8500 (default). |
| **Theme** | Dark atau Light. |

Perubahan berlaku di koneksi berikutnya.

## 14. Log

Buka dengan tombol log atau geser ke kiri. Isinya setiap langkah: proses connect, balasan payload, record type SlowDNS, IP publik, dan ping.

- **Copy**: menyalin seluruh log, untuk laporan.
- **Clear**: mengosongkan log.

## 15. About dan update

- **Version**: versi terpasang dan status update. Tap untuk cek sekarang. Kalau ada versi baru, tampil **x.y.z available**; tap untuk membuka Releases.
- Aplikasi mengecek GitHub sekali sehari. Banner di Home memberi tahu versi baru: **Download** membuka Releases, **×** menyembunyikan versi itu.
- **What's new**: catatan rilis. **Guide**: halaman ini.
- **Privacy policy**, **Terms of use**, **Licenses**.
- **Support**: grup Telegram.

## 16. Masalah umum

| Masalah | Yang dicek |
|---|---|
| Tertahan di **Connecting…** | Buka log. Cek host, port, dan password. Kalau pakai payload, coba template atau bug host lain. |
| Tersambung tapi tidak ada internet | Apakah ping target bisa dijangkau? Coba **DNS for apps** lain, misalnya **Automatic**. Untuk SSH, cek port UDPGW ke pemilik server. |
| SlowDNS lambat atau macet | Coba **Record type** atau **DNS resolver** lain, turunkan **EDNS0 size**, coba **UDP sockets** 2 atau 4. |
| Xray tidak ada balasan | Transport, path, dan Host header harus sama dengan server. Kalau pakai bug host, biarkan **Allow insecure** On. |
| Aplikasi bank tidak mau terbuka | Masukkan ke [Split tunnel](#12-split-tunnel). |
| Perangkat di hotspot tidak dapat internet | Tethering **Proxy** butuh proxy disetel di perangkat lain; **Root** butuh root. |
| Baris tidak bisa diubah | Stop VPN dulu; daftar dikunci selama tersambung. |
