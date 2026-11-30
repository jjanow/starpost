# (Working title: name TBD)

A fast, native, cross-platform email and calendar client for Linux, Windows and macOS, with Outlook-level mail and
calendar features and a custom retro-futurist console interface.

> Status: planning. No code yet. See [PLAN.md](PLAN.md) for the full design and build steps.

## Why

There is no Outlook for Linux. The usual workaround is an Electron wrapper around the Outlook and Gmail web apps.
Those wrappers don't fit into the desktop: notifications, tray, unread badges, `mailto:` links and calendar files
don't work well, and the mail lives in a web page, not on your machine. This project is a real desktop app instead:

- Native app with a normal installer and launcher, and auto-updates.
- Local-first: mail and calendars are synced to an on-disk store, so browsing and search are instant and work offline.
- Proper OS integration: system tray, desktop notifications, unread badge on the taskbar icon, default handler for
  `mailto:` links and `.ics` files, and passwords and tokens stored in the OS keychain.
- Email and calendar only. No chat, no office suite, no "productivity hub".

## Supported accounts

| Provider | How it connects |
|---|---|
| Outlook.com / Hotmail / Live (personal Microsoft accounts) | Microsoft Graph (OAuth) |
| Microsoft 365 work or school accounts | Microsoft Graph (OAuth) |
| Gmail | Gmail API + Google Calendar API (OAuth) |
| Google Workspace (work or school) | Gmail API + Google Calendar API (OAuth) |
| Any other provider (Fastmail, iCloud, Yahoo, self-hosted, ...) | IMAP + SMTP, CalDAV / ICS for calendars |

## Features (target)

Mail: unified and per-account inboxes, conversations, folders and labels, categories, flags, focused/other inbox,
rules, auto-replies, signatures, templates, send later, snooze, undo send, fast full-text search, rich HTML compose,
attachments, safe HTML rendering with remote content blocked by default.

Calendar: day, work week, week and month views, multiple calendars per account, meeting invites (accept, decline,
propose a new time), free/busy and scheduling, reminders, recurring events, time zones.

## Integration with other apps

The client runs a small background sync service that also offers a local, token-protected, read-mostly API
(and desktop-bus events on Linux). Other local apps can show unread counts, recent mail, upcoming events or parsed
package-tracking emails without logging in to the accounts a second time. The account and sync code is also
published as a separate Python package for apps that want to use it directly.

## Tech

Python 3.14, Qt 6 via PySide6 with a QML interface, SQLite (FTS5) for the local store, QtWebEngine for showing HTML
email in a sandbox, and Rust (via PyO3) for hot paths such as MIME parsing where it pays off. Packaged as native
installers (AppImage/Flatpak, Windows installer, macOS `.dmg`) with built-in auto-update.

## Legal and design notes

This is an independent, non-commercial project. Its look is an original design in a general retro-futurist console
style: all graphics are drawn by the app's own components, fonts are openly licensed (see `licenses/`), and it
contains no third-party sounds, logos or traced artwork. It is not affiliated with or endorsed by any TV or film
franchise, Microsoft or Google.

## Building

Not yet. Build, packaging and development instructions will be added as the code arrives (see PLAN.md, Phase 0).

## License

MIT. Bundled third-party components keep their own licenses (Qt/PySide6: LGPL, fonts: SIL OFL); see `licenses/`.
