# Privacy Policy

Tomato Injector · last updated 17 December 2026

Tomato Injector does not collect, sell or share personal data. It has no account, no ads and no analytics.

## What stays on your phone

- **Configs and settings**: accounts, payloads, SNI, SlowDNS keys and app settings are stored only in the app's private storage.
- **Log**: connection steps are kept in memory and in the app's storage. They leave the phone only when you copy or share them yourself.
- **Crash note**: if the app crashes, a short error report is saved and shown in the log on the next start. It is never sent anywhere.
- **App list**: Split tunnel reads the list of apps with a launcher icon to show it to you. The list is not stored or sent; only the apps you check are saved in the settings.
- **Camera**: used only while the QR scanner is open. Frames are read on the phone and never saved.

## What goes over the network

- **Your traffic** goes to the server you set in the config (SSH, Xray or SlowDNS). That server is run by you or your provider, not by Tomato Injector; its own privacy policy applies.
- **Public IP check**: after connecting, the app asks `ip-api.com` through the tunnel for the public IP and country, shown in the log.
- **Ping check**: the app requests the ping target (default `cp.cloudflare.com/generate_204`) through the tunnel to measure delay. You can change or turn it off in Settings.
- **DNS**: DNS for apps goes through the tunnel to the address set in Settings. A SlowDNS resolver you choose (operator DNS, 1.1.1.1, 8.8.8.8, Cloudflare DoH or Google DoT) receives the encrypted SlowDNS queries.
- **Update check**: once a day the app asks `api.github.com` for the latest release. GitHub sees your IP address and the app version in the request; nothing else is sent.

## Permissions

| Permission | Used for |
|---|---|
| VPN (asked by Android) | Routing apps through the tunnel |
| Internet, network state | Connecting and noticing network changes |
| Notifications | The status notification while connected |
| Foreground service | Keeping the VPN running |
| Camera (optional) | Scanning QR codes |

## Children

The app is not made for children and collects no data from anyone.

## Changes

Changes to this policy are published in this repository. The date at the top shows the last change.

## Contact

Telegram group [@tfnuklir](https://t.me/tfnuklir).
