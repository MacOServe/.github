# MacServ

**Your Mac, as a server.** MacServ is a free, native Mac app that brings back much of macOS Server: websites, databases, file sharing, users, backups and web apps. It installs and runs proven open-source servers from [Homebrew](https://brew.sh) and keeps them up to date.

[Website and help](https://macoserve.github.io/) · [Download](https://github.com/MacOServe/macserv/releases) · [Source](https://github.com/MacOServe/macserv) · [App profiles](https://github.com/MacOServe/macserv-apps)

<img src="https://raw.githubusercontent.com/MacOServe/macserv/main/Help/images/overview.png" alt="MacServ's Overview" width="820">

## What it does

- **Websites:** Apache with virtual hosts, redirects, password-protected folders, WebDAV and caching. Each website's PHP can run as its own account.
- **HTTPS:** self-signed certificates, certificate requests, or Let's Encrypt with automatic renewal.
- **Databases:** MariaDB and PostgreSQL with users and nightly backups, plus Valkey for apps' caches and queues.
- **Apps**, each with its own website. Built in: WordPress, MediaWiki, Nextcloud, Vaultwarden, Paperless-ngx, Docmost, Immich, Forgejo, SFTPGo, AdGuard Home and Jellyfin. From [community profiles](https://github.com/MacOServe/macserv-apps#apps): Audiobookshelf, Baïkal, BentoPDF, An Otter Wiki, Beszel, Calibre-Web, Euro-Office Docs, FreshRSS, Kanboard, ONLYOFFICE Docs, OpenProject, qBittorrent, Termix and Uptime Kuma. Or import a `docker-compose.yml`.
- **Sign-in** in front of your apps, with an optional one-time code or passkey.
- **Containers** with Apple's own container tool.
- **File sharing** with macOS's SMB server, Time Machine destinations, and sharing-only accounts and groups.
- **This Mac:** scheduled backups and tasks, power and sleep, built-in services, monitoring, alerts and safe updates with rollback.

<table>
  <tr>
    <td><img src="https://raw.githubusercontent.com/MacOServe/macserv/main/Help/images/apps.png" alt="Apps" width="400"></td>
    <td><img src="https://raw.githubusercontent.com/MacOServe/macserv/main/Help/images/web.png" alt="Web" width="400"></td>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/MacOServe/macserv/main/Help/images/file-sharing.png" alt="File Sharing" width="400"></td>
    <td><img src="https://raw.githubusercontent.com/MacOServe/macserv/main/Help/images/containers.png" alt="Containers" width="400"></td>
  </tr>
</table>

## Repositories

| | |
|---|---|
| [macserv](https://github.com/MacOServe/macserv) | The app (Swift, SwiftUI), its privileged helper, and its help. Apache-2.0. |
| [macserv-apps](https://github.com/MacOServe/macserv-apps) | App profiles: short YAML files describing web apps that run in containers. Add yours with a pull request. MIT. |
| [macoserve.github.io](https://github.com/MacOServe/macoserve.github.io) | The website and online help. |

Needs an Apple silicon Mac with macOS 15 or later (containers need macOS 26). MacServ isn't affiliated with Apple.
