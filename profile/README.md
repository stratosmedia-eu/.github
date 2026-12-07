<p align="center">
  <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/stratos-banner.png" alt="Stratos Media Platform: Player, Server, Manager, Worker, Relay, Media Engine" width="900">
</p>

<p align="center"><b>Stratos. Your media world.</b></p>

Stratos is a **self-hosted media server and a family of apps** for six kinds of media in one place:
films and TV, music, audiobooks, podcasts, ebooks and comics. It is built as a modern alternative to
Jellyfin and Plex that keeps what people like about them and fixes what annoys them.

Your library stays on your own hardware. **No ads, no tracking, no third-party analytics.** The server
contacts only the outside services its admin switches on.

<p align="center">
  <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/mockup-tv-home.webp" alt="Mockup of the Stratos TV home screen" width="760">
  <br><sub><i>Design mockup of the Stratos home screen on a TV. The films and their artwork are made up.</i></sub>
</p>

## What we are building

| | Part | What it is |
|---|------|-----------|
| <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/icon-server.png" width="48" alt=""> | **Stratos Media Server** | Headless server: scanning, metadata, transcoding, streaming, accounts and profiles, a documented REST API. .NET, SQLite or PostgreSQL. Also speaks enough of the Jellyfin API that existing Jellyfin apps can use it. |
| <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/icon-player.png" width="48" alt=""> | **Stratos Player** | The app for Android TV and Google TV, Fire TV, phones, tablets, desktop and the browser. Light: nothing in it manages a server. |
| <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/icon-manager.png" width="48" alt=""> | **Stratos Server Manager** | The same app with server administration added: setup, libraries, accounts. For whoever runs the server. |
| <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/icon-tv.png" width="48" alt=""> | **Stratos for Samsung and LG** | The player for Samsung Tizen and LG webOS TVs. |
| <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/icon-relay.png" width="48" alt=""> | **Stratos Media Relay Server** | An optional, federated relay that helps apps reach a home server from outside, without carrying the media itself. Anyone can run one. |
| <img src="https://raw.githubusercontent.com/stratosmedia-eu/.github/main/profile/icon-engine.png" width="48" alt=""> | **Stratos Media Engine** | The media processing library behind the server. |

## Repositories

| Repository | Contents | Licence |
|---|---|---|
| [**stratos-server**](https://github.com/stratosmedia-eu/stratos-server) | Stratos Media Server, its built-in plugins, the SDK and the plugin interfaces | AGPL-3.0 (SDK and plugin interfaces MIT) |
| [**stratos-client**](https://github.com/stratosmedia-eu/stratos-client) | Stratos Player and Stratos Server Manager: one Flutter code base, two builds | GPL-3.0 |
| [**stratos-tv**](https://github.com/stratosmedia-eu/stratos-tv) | Stratos for Samsung Tizen and LG webOS | MPL-2.0 |
| [**stratos-relay**](https://github.com/stratosmedia-eu/stratos-relay) | Stratos Media Relay Server | AGPL-3.0 |
| **stratos-media-engine** | Stratos Media Engine | LGPL-2.1-or-later |

The four product repositories are **open source and public**; the media engine follows later. Stratos is in early development, and outside contributions are not open yet.

## Where we are

1. **Foundations: done.** Server identity, accounts, the database layer and the plugin host.
2. **Home use: in progress.** Scanning, metadata, playback and progress work with existing Jellyfin
   apps, and our own apps run on Android TV, phones, desktop and Samsung TVs.
3. **Household:** profiles, resume and Continue Watching everywhere, NAS installs, and an API preview
   for client developers.
4. **Pre-release, repositories open:** hardware transcoding, music, network-share libraries, LG webOS
   and remote access.
5. **Version 1:** films, TV and music done well, Watch Together, and a store for plugins and skins.
   Audiobooks, podcasts, ebooks and comics follow after it.

## Open source

The server and relay are **AGPL-3.0**, the apps **GPL-3.0** (the TV app **MPL-2.0**), and the SDK and
plugin interfaces **MIT**, so anyone can build on them. Outside contributions are not open yet; this
page will say when they are.

---

*"Stratos" and the Stratos logo are names of this project; please do not use them for other products.*
