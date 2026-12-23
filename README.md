# Leo Code

**Leo Code** is a free, open-source VPN client for Android, Windows, macOS,
and Linux. It works with a Firefox Account and carries your internet traffic
through Mozilla's servers, on Fastly's infrastructure, over secure
HTTP/1.1, HTTP/2, and HTTP/3 tunnels. It is completely free, with no ads.

> **Unofficial project.** Leo Code is an independent project. It is not
> made, owned, sponsored, or endorsed by Mozilla, and is not affiliated
> with Mozilla in any way. See the [disclaimer](#disclaimer).

## Fork of Arman VPN — credit and license

Leo Code is a **fork of [Arman VPN](https://github.com/armanlife/arman-vpn-client)**
by [armanlife](https://github.com/armanlife), based on upstream commit
`d42be7573ae36d512dd178b54b61304174a53c3e` (2026-12-15). The original
project, its architecture, and the great majority of this code are the work
of the Arman VPN developer and contributors — thank you.

Both projects are licensed under the **GNU General Public License v3.0**
(see [LICENSE](LICENSE)). This fork keeps the GPL-3.0 license and the
upstream copyright/license notices, and marks its changes below, as the
license requires.

### What changed in this fork

- **Name and identity:** user-facing name changed from Arman VPN to
  **Leo Code** — app title in all 15 localizations, Android label, Windows
  window/installer names, macOS product name, Linux window/desktop-entry
  names, tray/console/dashboard strings, backup file names, and the
  per-user data folder (`Leo Code`).
- **New visual identity:** the indigo/navy theme was replaced with a
  charcoal-black + orange scheme in the Flutter app (seed color, scaffold,
  cards, navigation rail, phone-home palette, light and dark) and in the
  Go core's web dashboard (CSS accent/surface/gradient variables).
- **Package name:** the Flutter package was renamed `arman_vpn` → `leo_code`.
- **Updates:** the source/update links now point at this repository
  (`bakhshizadehali914-source/leo-code-vpn`) and its own `updates.json`
  manifest location, so Leo Code does not pull Arman VPN updates. Release
  file names use the `Leo-Code-` prefix. No Leo Code release is published
  yet.
- **User agents** for update/connection checks now name `leo-code`.

### What intentionally did not change

Internal names that other components depend on were kept to avoid breaking
the build: the core executables (`arman-vpn-core`, `arman-vpn-tun`), the
Go module path (`github.com/armanlife/arman-vpn-client/core`), the Android
application ID/package (`com.arman.firefoxvpn`), the Linux binary name and
application ID, the TUN service name, and the relay/update protocol
headers. Renaming those is future work, to be done with matching changes in
the build scripts and tests.

### Repository snapshot note

This repository was first published as a text-only snapshot, which cannot
carry binary files. The 72 binary assets (fonts, launcher/tray icons, logo,
screenshots) are listed in [OMITTED-BINARIES.md](OMITTED-BINARIES.md) and
are **not in this tree yet**, so it is not build-complete until they are
restored from upstream. The translated READMEs under `docs/readme/` are
upstream's and still describe Arman VPN downloads.

## Features

Inherited from Arman VPN:

- Cross-platform: Android (including Android TV), Windows, macOS, Linux
- Free: 50 GB a month for every Firefox Account, no ads
- Mozilla's servers: choose a country with a ping test, or let the app
  pick the best server
- Fast, stable connections over HTTP/1.1, HTTP/2, and HTTP/3, with
  Firefox's own TLS fingerprint (uTLS)
- Smart routing (split tunneling) for sites and apps
- TLS fragmentation, upstream SOCKS5 proxy, and a relay server for blocked
  networks
- Backup/import of accounts and settings
- Advanced options: IPv4/IPv6/dual-stack, custom MTU, encrypted DNS
  (DNS over HTTPS)
- 15 languages, including English and Persian; light and dark themes
- A web panel and terminal management for headless Linux servers, plus
  Docker and OpenWrt guides in `docs/`

## Building

The Flutter app lives in `app/` and the Go core in `core/`. See
`core/doc/DEVELOPMENT.md` and the scripts in `scripts/`. Note the
snapshot note above: restore the omitted binary assets first.

## Known limitations

What Mozilla's servers do not carry:

- **TCP:** ports 80, 443, 8080, and 8443 only. Other ports, such as mail
  (25, 465, 587, 993) and SSH (22), are refused. Git over SSH to GitHub is
  the exception: it goes through port 443 by itself.
- **UDP:** ports 80, 443, 3478, 8080, 8443, and 49152-65534 only. Calls
  and games on other ports do not go through. Browsers and most apps work
  normally.

## Acknowledgements

Leo Code stands on [Arman VPN](https://github.com/armanlife/arman-vpn-client)
and, through it, on these open-source projects: Flutter, Go, quic-go,
uTLS, sing-tun, gVisor, Aether, hev-socks5-tunnel, Iran-v2ray-rules,
v2ray-rules-dat, and iran-hosted-domains. Sincere thanks also to Mozilla
and Fastly; neither is involved in this project.

## Disclaimer

This app is an independent, unofficial client. It is not a Mozilla
product: Mozilla did not make it, does not own, sponsor, or endorse it,
and has no part in its development or support. Questions and problems
about Leo Code belong in this repository, not with Mozilla or with the
Arman VPN project.

You sign in with your own Mozilla account. The account's terms, data
limit, and availability are set by Mozilla. Your password and sign-in
tokens stay on your device.

## License

GPL-3.0 — see [LICENSE](LICENSE).
