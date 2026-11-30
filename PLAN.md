# Email & Calendar Client: Plan

A fast, native, cross-platform email and calendar client with Outlook-level mail and calendar features, built for a
Linux desktop first (KDE Plasma), and shipped for Windows and macOS too. It replaces an Electron wrapper around the
Outlook and Gmail web apps that integrates poorly with the OS.

This file is the hand-off document for future build sessions (human or LLM). Read all of it before starting work,
follow the phase order, and add every decision to the Decisions log at the end.

## Rules for every session

- **Branding and legal (standing constraints; never relax them):**
  - The public name, window title, package names, desktop entry, icons, store listings and docs must not use the
    names or terms of any TV/film franchise or its fictional interface, ships, organisations or devices, nor its
    insignia. The repo folder name is local only and is not the product name. The app name is still TBD; use the
    placeholder `appname` (package) / `AppName` (display) until it is chosen, and keep it in one constants module so
    renaming is one edit.
  - Build every UI element as our own component in the general style. Do not trace, copy or screenshot-match
    screen-used graphics, and do not download fan-made asset packs.
  - No sounds taken from any show. Sounds, if any, are original or CC0 with the source recorded in `licenses/`.
  - Fonts: only fonts with a verified open license (SIL OFL or Apache 2.0), bundled with their license text in
    `licenses/`. Do not use "themed" fan fonts; many are clones of commercial typefaces. Candidates to check:
    Antonio (OFL), Oswald (OFL), Bebas Neue (OFL), League Gothic (OFL). Record each font's source URL and license.
  - Non-commercial: no paid tiers, ads, donations-for-features or store sales.
- **Privacy:** the repo is public. Never commit real email addresses, account names, tenant names, tokens, OAuth
  client secrets, mail samples or screenshots that show real mail. Test fixtures use invented data
  (`example.com`, `example.org`).
- **No AI attribution** anywhere (commits, PRs, docs, comments).
- Commit at each natural checkpoint (a step building and passing tests). WIP commits are fine.
- Keep the data layer free of Qt UI imports so the sync service and the shared core package stay headless.

## Requirements

- Native desktop app on Linux (primary), Windows and macOS. Launches from the app menu/taskbar like any other app;
  no terminal, no `python ...` command, no Python install needed by users.
- Auto-update on every platform (see Packaging).
- **Email and calendar only.** Contacts exist only as far as needed for address autocomplete, the people picker in
  meeting invites, and (optionally) birthdays for the dashboard. No tasks/To Do, notes, Teams, OneDrive, etc.
- Supports these account types (all four are in daily use and must work at the end of Phase 3):
  1. Personal Microsoft account (Outlook.com / Hotmail)
  2. Microsoft 365 work/school account (a school tenant)
  3. Gmail (consumer Google account)
  4. Google Workspace account (a school tenant)
  5. Generic IMAP/SMTP + CalDAV/ICS (any other provider; required for completeness)
- Fast. Performance targets (measured on the dev machine, checked in CI-like local benchmarks):
  - Cold start to an interactive inbox ≤ 1.5 s; warm start ≤ 0.5 s.
  - Smooth 60 fps scrolling in a 100,000-message folder.
  - Full-text search over 100,000 messages ≤ 150 ms to first results.
  - Opening a cached message ≤ 100 ms.
  - New mail shown ≤ 5 s after it arrives (push / IDLE / delta).
- Local-first: the UI reads only the local store. The network is used only by the sync service.
- Good OS integration (the main complaint about the current client). See "OS integration".
- Modern, responsive UI in the retro-futurist console style (see "UI design"), with dark and light variants and
  system theme following.
- Accessible: keyboard-driven (Outlook-compatible shortcuts as an option), screen-reader labels on controls, scalable
  text, a high-contrast variant.
- No cloud AI. Any smart features (e.g. priority sorting) use rules or an optional local model, matching the
  personal-dashboard project.

## Stack

- **Python 3.14 + PySide6 (Qt 6) with a QML interface.** Same stack as the personal-dashboard project, so code,
  packaging approach and conventions can be shared.
- **SQLite** (WAL mode) for the local store, **FTS5** for search.
- **QtWebEngine** to show HTML mail bodies only, in a locked-down profile: JavaScript off, no remote content unless
  the user allows it per sender, custom URL scheme for inline `cid:` images, links open in the system browser.
- **Rust via PyO3 + maturin** for hot paths where it pays off. Planned candidates, each adopted only if a benchmark
  shows the Python version misses a target:
  - MIME parsing and header decoding (`mail-parser` crate) for initial sync of large mailboxes.
  - HTML-to-text and snippet generation for the list and FTS index.
  - Bulk import of IMAP FETCH responses.
  HTML sanitising uses `nh3` (Python binding of the Rust `ammonia` crate) from the start.
  The Rust crate lives in `rust/` and builds into one extension module (`appname._native`). Every native function
  has a pure-Python fallback with the same tests, so development works without a Rust toolchain.
- Key Python libraries (verify current versions and licenses at Phase 0): `msal` (Microsoft OAuth),
  `google-auth` / `google-auth-oauthlib` (Google OAuth), `httpx` (HTTP/2 client for Graph and Google APIs),
  `aioimaplib` or `imapclient` (IMAP; pick after testing IDLE/CONDSTORE/QRESYNC support), `aiosmtplib`,
  `caldav`, `icalendar` + `python-dateutil`/`zoneinfo` (recurrence and time zones), `keyring`, `platformdirs`,
  `nh3`, `tomlkit`.
- License: MIT. PySide6 (LGPL) stays a separate, replaceable library in the one-folder build.

## Architecture

Two processes, one executable.

```
┌──────────────── UI process (QML) ────────────────┐      ┌──────────── sync service (headless) ────────────┐
│ windows, views, compose, calendar                │      │ accounts + OAuth tokens (OS keychain)           │
│ reads the store directly (read-only SQLite)      │◄────►│ connectors: Graph, Gmail/GCal, IMAP/SMTP, CalDAV │
│ sends commands over local IPC                     │ IPC  │ sync scheduler, push/IDLE/delta, outbox, undo   │
│ QtWebEngine pane for HTML bodies only            │      │ SQLite store (single writer) + FTS5             │
└───────────────────────────────────────────────────┘      │ local API for other apps (dashboard)            │
                                                           └──────────────────────────────────────────────────┘
```

1. **One executable, two roles.** `appname` with no arguments opens the window and starts the sync service in the
   background if it is not running (single-instance lock; a second launch focuses the existing window). The
   service role is started by the app itself (`appname --service`, never typed by users) and can also run at login
   for notifications while the window is closed ("Run in background" setting, tray icon).
2. **Sync service is the only writer** to the store. The UI opens the database read-only and gets change
   notifications over IPC, so the UI never blocks on network or writes.
3. **Local IPC:** JSON-RPC over a Unix domain socket (Linux/macOS) or named pipe (Windows), via `QLocalSocket` /
   `QLocalServer`. The same RPC methods back the external local API (see "Dashboard integration").
4. **Connector interface.** Each provider implements one interface: `list_folders`, `sync_folder` (incremental,
   with a stored sync token), `fetch_body`, `fetch_attachment`, `move`, `copy`, `delete`, `set_flags`,
   `set_categories/labels`, `send`, `save_draft`, plus calendar: `list_calendars`, `sync_events`, `create/update/
   delete_event`, `respond_to_invite`, `free_busy`. Optional capabilities (rules, auto-replies, focused inbox,
   server-side send later) are declared as capability flags; the UI hides what an account cannot do or falls back
   to a client-side version.
5. **Data model must handle labels, not just folders.** A Gmail message can be in many labels at once; Microsoft
   and IMAP messages are in one folder. Model: `message` (one row per server message per account) +
   `message_location` (many-to-many with folders/labels) + `thread`. Categories (Microsoft) and labels
   (Gmail) map to one shared "tags" concept in the UI where it makes sense.
6. **Bodies and attachments** are stored on disk under the data folder (content-addressed), not as SQLite blobs.
   Headers, snippets and metadata in SQLite. Configurable "keep full bodies for the last N months" for disk use.
7. **Outbox and undo send:** sends go to a local outbox with a delay (undo window, send later). The service sends
   when due, also handling offline retry.
8. **Secrets** (refresh tokens, app passwords) in the OS keychain via `keyring` (Secret Service/KWallet on Linux,
   Credential Manager on Windows, Keychain on macOS). Never in config files or logs.
9. **Per-user profile** in standard folders via `platformdirs` (same convention as personal-dashboard):
   - Linux: `~/.config/appname` (config TOML), `~/.local/share/appname` (store, bodies), `~/.cache/appname`
   - Windows: `%APPDATA%\AppName`, `%LOCALAPPDATA%\AppName`
   - macOS: `~/Library/Application Support/AppName`, `~/Library/Caches/AppName`
10. **Shared core package.** The connectors, data models, store schema and API client are a separate,
    UI-free package (`appname-core`) in this repo (`core/`), so the personal-dashboard can import it.

## Connectors

| Account type | Mail | Calendar | Push / incremental sync | Notes |
|---|---|---|---|---|
| Personal Microsoft (Outlook.com) | Microsoft Graph | Graph | Graph delta queries; change notifications need a public webhook, so poll delta every 30–60 s instead | `consumers` authority |
| Microsoft 365 work/school | Graph | Graph | Same as above | `organizations` authority; tenant may require admin consent |
| Gmail | Gmail API | Google Calendar API | `history.list` with `historyId`; poll every 30–60 s (Pub/Sub push needs a server) | Labels, not folders |
| Google Workspace | Gmail API | Google Calendar API | Same | Workspace admin may block unverified apps |
| Generic | IMAP + SMTP | CalDAV, or read-only ICS URL | IMAP IDLE, CONDSTORE/QRESYNC | Autodiscover via provider DB + DNS SRV (RFC 6186) |

- **Do not build on EWS.** Microsoft retired EWS for Exchange Online (announced for October 2026). Verify the current
  status once; use Graph for everything Microsoft.
- **Fallback path for Microsoft and Google accounts:** IMAP/SMTP with OAuth (XOAUTH2) + CalDAV where offered, for
  accounts where API consent is blocked. Fewer features (no categories/rules/auto-replies sync), but mail works.
- Outlook-parity features that need provider APIs:
  - Graph: categories (`outlookCategory`), focused inbox (`inferenceClassification`), inbox rules (`messageRules`),
    automatic replies (`mailboxSettings`), deferred send (extended property `PidTagDeferredSendTime`), meeting
    responses, `getSchedule` for free/busy, `findMeetingTimes`.
  - Gmail: labels, filters (`settings.filters`), vacation responder (`settings.sendAs`/`vacation`), send-as aliases,
    signatures. Scheduled send is not in the API: do send-later client-side via the outbox.
  - Google Calendar: events, ACL'd calendars, `freebusy.query`, invites via attendees + `sendUpdates`.

### OAuth (the main risk; settled in Phase 0)

- The app needs its own OAuth client registrations:
  - **Microsoft:** an Azure app registration (public client, "accounts in any organizational directory and personal
    Microsoft accounts"), loopback redirect, delegated scopes `Mail.ReadWrite`, `Mail.Send`, `MailboxSettings.ReadWrite`,
    `Calendars.ReadWrite`, `Contacts.Read`, `User.Read`, `offline_access`. Use MSAL with the auth-code + PKCE flow in
    the system browser; device-code flow as a fallback.
  - **Google:** a Google Cloud OAuth client (Desktop app type), loopback redirect, PKCE. Full Gmail access is a
    *restricted* scope: a publicly distributed app needs Google verification plus a paid security assessment, which
    a non-commercial project won't pay for. Plan: ship a "bring your own client ID" setting (with a step-by-step
    guide in the docs) and let the default build use the author's client for personal use. Confirm the current
    rules: in "Testing" status refresh tokens expire after 7 days; check whether an unverified app "In production"
    with few users avoids that, and what warning screen users see.
- Client IDs are not secrets for public clients, but keep any client secret (Google desktop clients have a
  non-confidential one) out of the repo; load from a config file or build-time variable.
- **School tenants:** both school accounts may block third-party apps or require admin consent. Phase 0 tests each
  real account; record the result (works / needs consent / blocked → IMAP fallback / unsupported) in the Decisions
  log, without naming the tenant.

## OS integration

Required (the reason this project exists):

- Desktop entry with a correct `StartupWMClass` / app ID so the taskbar groups the window with its launcher; app
  icon at all sizes; Windows Start menu shortcut and AppUserModelID; macOS bundle ID.
- Default handler registration for `mailto:` (and `webcal:`), and `.eml` / `.ics` file associations; a settings
  button to "make default" on each OS (on Linux via `xdg-mime` and the desktop entry's `MimeType=`).
- Desktop notifications for new mail and reminders with actions (open, mark read, archive, snooze, join meeting):
  freedesktop notifications on Linux, toast notifications on Windows, UserNotifications on macOS.
- Tray icon (StatusNotifierItem on KDE; `QSystemTrayIcon` covers all three OSes) with unread count and quick actions.
- Unread badge on the taskbar/dock icon: `com.canonical.Unity.LauncherEntry` D-Bus API on Linux (KDE Plasma task
  manager supports it), overlay icon on Windows, dock badge on macOS.
- Optional start at login (autostart entry / registry Run key / login item), started hidden to tray.
- Single instance; second launch with a `mailto:` argument opens compose in the running instance.
- Native file dialogs, drag and drop of attachments in and out, system proxy settings, spell check (Hunspell
  dictionaries via QtWebEngine for the compose editor).
- Linux: D-Bus service exposing unread counts and signals (see Dashboard integration); respects KDE/GNOME dark mode.

## UI design

- Style: a retro-futurist starship-console look, drawn entirely by our own QML components:
  - Black (or near-black) background with flat, saturated color blocks (oranges, peaches, lilacs, blues).
  - Thick rounded "elbow" frames joining a horizontal top bar and a vertical sidebar.
  - Pill-shaped and half-rounded buttons, segmented bars, small numeric codes as decoration (generated, meaningless).
  - Condensed, uppercase, openly licensed typeface for chrome; a normal readable font (system UI font or an OFL
    sans like Inter) for message text and compose.
- Our own palette and proportions, defined as **theme tokens** (colors, radii, spacing, font roles) in one file, in
  the same spirit as the personal-dashboard theme tokens, so the two apps can share them. Provide at least: Dark
  (default), Light, High-contrast, and a "Plain" theme that drops the decorative chrome for people who want a
  conventional look.
- Layout: elbow frame holds navigation (Mail, Calendar, Search, Settings) on the sidebar and account/folder tree
  below it; three-pane mail view (folders | list | reading pane) with the reading pane right or bottom or off;
  calendar with day/week/work week/month and a mini month.
- Message content keeps a neutral, readable look inside the frame: HTML mail is shown as its sender designed it.
- Animation is subtle and short (≤150 ms), and turns off with the OS "reduce motion" setting.
- Component library in `app/qml/components/` (Elbow, PillButton, Bar, Panel, Readout, ListRow, etc.), built and
  previewed in a component gallery window (`appname --gallery`, a developer flag) before screens use them.

## Outlook parity checklist (email + calendar)

Mail:
- [ ] Unified inbox and per-account inboxes; favorites; folder tree with unread counts
- [ ] Conversation view toggle; sort, group, filter (unread, flagged, mentions, attachments)
- [ ] Focused / Other (Graph accounts; rules-based equivalent elsewhere, optional)
- [ ] Flags with due dates, categories/labels with colors, pin, snooze, mark read/unread, archive, sweep
- [ ] Rules (server-side where supported, client-side otherwise), junk/spam handling, block sender
- [ ] Automatic replies (out of office)
- [ ] Compose: rich HTML editor, plain-text mode, signatures per account, templates (quick parts), inline images,
      attachments (drag/drop, large-file warnings), reply/reply all/forward/forward as attachment, @mentions,
      read/delivery receipts, importance, send as/aliases, address autocomplete
- [ ] Send later, undo send, drafts synced to server
- [ ] Search: instant local FTS with operators (`from:`, `to:`, `subject:`, `has:attachment`, `before:`, `after:`,
      `in:`), plus server search fallback for mail not cached locally
- [ ] Safe rendering: remote images blocked by default, per-sender allow, phishing link warnings, S/MIME status
      display (signing/encryption later, optional)
- [ ] Print, save as `.eml`, open `.eml`/`.msg` (`.msg` read-only via `extract-msg`, optional)
- [ ] Keyboard shortcuts (own set + "Outlook" preset)

Calendar:
- [ ] Day, work week, week, month views; multiple calendars with colors and show/hide; mini month; time zones
- [ ] Create/edit events, all-day, recurrence (with exceptions), reminders, categories, show-as (busy/free/tentative)
- [ ] Meeting invites: send, accept/tentative/decline with or without response, propose new time, track responses
- [ ] Scheduling assistant: free/busy for attendees (Graph/Google), suggested times
- [ ] Invites arriving by mail (iMIP / `.ics` attachments) shown in the reading pane with RSVP buttons
- [ ] Online meeting links detected and a "Join" button in reminders
- [ ] Subscribe to ICS URLs (read-only); import/export `.ics`

## Dashboard integration (personal-dashboard project)

The dashboard (Python + PySide6/QML, sibling repo) plans tiles for email summary, calendar, incoming packages
(parsed from carrier emails) and birthdays, each with Google, Microsoft or IMAP/CalDAV providers. Decided: **both**
integration paths.

1. **Shared library (`appname-core`)**: the connectors, OAuth helpers, models and API client as a UI-free Python
   package. The dashboard can use it directly when this client is not installed (it then manages its own login).
2. **Local API from the running sync service (preferred by the dashboard when available)**, so accounts are signed
   in once, in the mail client:
   - Transport: HTTP/JSON over the same local socket/pipe (no TCP port), plus a localhost TCP option off by default.
   - Auth: a per-client token the user approves once in the mail client ("Allow Personal Dashboard to read
     unread counts and upcoming events?"), stored in each app's keychain entry.
   - Read endpoints (versioned, `/v1/...`): accounts (no secrets), unread counts per account/folder, recent or
     important messages (headers + snippet), search, events in a date range, today's agenda, next meeting,
     parsed package-tracking items (carrier, tracking number, status from email), birthdays from contacts (optional).
   - A few write actions behind separate permission: mark read, open a message or event in the client window.
   - Change events: D-Bus signals on Linux (`UnreadChanged`, `NewMail`, `EventReminder`) and a server-sent events
     stream on all OSes.
   - OpenAPI description in `docs/api.md`; the dashboard's provider is written against it.
3. **Package-tracking extraction** lives in the core (carrier sender rules + tracking-number regexes) so both apps
   use the same parser; results are cached in the store.
4. Shared conventions with the dashboard: `platformdirs` profile layout, TOML config, `keyring` for secrets, theme
   token format, Python 3.14, PyInstaller/Nuitka packaging, MIT.

## Packaging and updates

- **Executable:** PyInstaller one-folder build (Nuitka compared in Phase 0 for startup time and size; pick the faster
  one that builds cleanly). Users never install Python or run commands.
- **Linux:** AppImage with embedded update information (zsync from GitHub Releases) as the main download; `.desktop`
  entry, icons and MIME associations installed on first run (with user consent) or via an integration helper.
  Flatpak (Flathub) as a second channel once stable: it is updated by Discover / GNOME Software.
- **Windows:** installer with Start menu entry, uninstaller, protocol and file associations.
- **macOS:** `.app` in a `.dmg`; universal or per-arch builds.
- **Auto-update:** evaluate **Velopack** first (cross-platform installer + updater with delta updates and GitHub
  Releases support; confirm its Python SDK status and maturity). Fallback: a small built-in updater that checks the
  GitHub Releases API, downloads the platform package, verifies a signature (minisign/ed25519 key; public key
  embedded in the app), and swaps it in on restart. Settings: check automatically (default on), channel
  stable/beta, "install on quit".
- **Code signing:** Windows: apply to SignPath Foundation (free for open-source) or use Azure Trusted Signing;
  macOS: Developer ID + notarization only when a Mac build is actually needed; Linux: sign update metadata only.
- **CI:** GitHub Actions builds all platforms on tagged releases only (same policy as personal-dashboard).
  Day-to-day testing uses local Linux builds; Windows builds can be smoke-tested under Wine.
- Every release has hand-written release notes.

## Repo layout (target)

```
core/                 appname-core: connectors, models, store schema, sync engine, API client (no Qt UI imports)
  appname_core/
    connectors/       graph.py, gmail.py, gcal.py, imap.py, smtp.py, caldav.py
    auth/             microsoft.py, google.py, keychain.py
    store/            schema.sql, migrations/, db.py, fts.py
    sync/             scheduler.py, outbox.py
    parsing/          mime.py (Python fallback), tracking.py, ical.py
    api/              server.py, client.py, models.py
app/                  the desktop app (service role + UI role)
  appname/
    main.py           entry point, single instance, role switch
    service/          sync service host, IPC server, D-Bus, notifications, tray
    ui/               Python view models exposed to QML
    qml/              screens/ and components/
    theme/            tokens.toml, themes
rust/                 PyO3 crate -> appname._native (optional speedups)
packaging/            pyinstaller/nuitka specs, AppImage, Flatpak manifest, Windows installer, macOS, icons
docs/                 user guide, OAuth setup (bring your own client ID), api.md, architecture.md
licenses/             third-party licenses, fonts, sounds
tests/                unit, connector fakes, store, benchmarks
```

Python tooling: `uv` for environments and lockfile, `ruff` (lint + format), `mypy` or `pyright` (strict on `core/`),
`pytest` + `pytest-qt`. Rust: `maturin`, `cargo clippy`, `cargo fmt`.

## Phases

Each phase ends with acceptance checks a session can verify. Don't start a phase until the previous one passes.

### Phase 0: Foundations and risk checks
1. Repo skeleton per the layout, `uv` project with `core/` and `app/` packages, ruff/pyright/pytest set up,
   `licenses/` folder, `CONTRIBUTING.md` with the branding and privacy rules above.
2. "Hello" app: QML window, tray icon, single instance, notification, `mailto:` handler, unread badge (fake count).
3. Package it (PyInstaller and Nuitka), produce an AppImage, launch it from the KDE menu and taskbar, and **prove
   auto-update**: release v0.0.1 and v0.0.2 to a test GitHub release and have v0.0.1 update itself.
4. OAuth spikes: register the Azure and Google clients; sign in to each of the four real account types; call one
   mail and one calendar endpoint each; store refresh tokens in the keychain; confirm refresh works after restart.
   Record per-account results (and Google token-expiry behavior) in the Decisions log.
5. Font licensing: choose the chrome font(s); bundle with license texts.
6. Check library choices (IMAP library, Velopack Python support, PySide6 on 3.14, free-threaded build usefulness).
**Done when:** the hello AppImage installs, launches from the menu with the correct taskbar grouping and icon,
updates itself, and all four accounts authenticate (or have a recorded fallback).

### Phase 1: Core data layer and Graph mail (headless)
1. Store schema (accounts, folders/labels, messages, locations, threads, bodies, attachments, sync state, outbox),
   migrations, FTS5 index.
2. Connector interface + Microsoft Graph mail connector (folders, delta sync, bodies, attachments, flags,
   categories, move/delete, send, drafts).
3. Sync service process with IPC, scheduler, outbox, offline retry. CLI debug tool (developer use only) to inspect
   the store.
4. Benchmarks with a generated 100k-message fixture mailbox: insert speed, FTS speed. Add Rust MIME parsing here
   only if targets are missed.
**Done when:** both Microsoft accounts sync to the store incrementally, sends work, search over a 100k fixture
meets the target, and tests run against recorded/fake API responses (no live accounts in tests).

### Phase 2: Mail UI and the visual design
1. Theme tokens and component library + gallery.
2. Main window: elbow frame, navigation, folder tree, virtualized message list, reading pane (sandboxed
   QtWebEngine), conversation view.
3. Compose window: rich editor, attachments, signatures, autocomplete, undo send, send later.
4. Notifications with actions, tray menu, badge with real counts, `mailto:` opens compose.
**Done when:** daily mail use on the Microsoft accounts works entirely in the app, and the scroll/open/start
targets are met in the packaged build.

### Phase 3: Google and generic connectors
1. Gmail API connector (labels model, history sync, send, drafts, filters, vacation).
2. IMAP/SMTP connector (IDLE, CONDSTORE/QRESYNC, XOAUTH2 and password auth, autodiscover).
3. Unified inbox across accounts.
**Done when:** all four real accounts plus one generic IMAP test account (e.g. a local Dovecot container) work for
daily mail.

### Phase 4: Calendar
1. Calendar models (events, recurrence, exceptions, time zones, attendees), Graph and Google Calendar connectors,
   CalDAV and ICS subscription.
2. Views: day, work week, week, month, mini month, agenda; create/edit; reminders as notifications.
3. Invites: RSVP from calendar and from mail (iMIP), propose time, free/busy and scheduling assistant.
4. `.ics` and `webcal:` handlers.
**Done when:** all four accounts' calendars sync both ways and invites work between a Microsoft and a Google
account.

### Phase 5: Outlook parity and polish
Work through the parity checklist: rules, auto-replies, focused inbox, categories UI, templates, snooze, search
operators, print, keyboard presets, accessibility pass, Light/High-contrast/Plain themes, settings UI, first-run
account setup wizard, user guide.

### Phase 6: Dashboard integration
1. Split out and version `appname-core` as an installable package.
2. Local API v1 (socket + optional TCP), client-token approval UI, D-Bus signals, SSE stream, `docs/api.md`.
3. Package-tracking parser and birthdays endpoint.
4. Write (or hand over a spec for) the dashboard's provider using the API, with the shared-library fallback.
**Done when:** the personal-dashboard shows unread counts, today's agenda and packages from the running client
without its own login.

### Phase 7: Release
Windows and macOS builds and smoke tests, code signing, Flatpak manifest, GitHub Actions release pipeline,
release notes, docs site or docs folder complete, v1.0.

## Research tasks

- Google restricted-scope rules for a public, non-commercial, unverified desktop app; token lifetime in Testing vs
  Production; exact "bring your own client ID" steps.
- Whether either school tenant allows user consent for a third-party app, or needs admin consent; IMAP+OAuth
  fallback availability on each.
- EWS retirement status for Exchange Online (confirm, then never mention again).
- Velopack Python SDK maturity vs AppImage zsync + custom Windows/macOS updater.
- PySide6 and Python 3.14 free-threaded build: supported? worth using in the sync service?
- Best IMAP library for IDLE + QRESYNC under asyncio.
- Rich-text compose: QML `TextArea` rich text vs a sandboxed QtWebEngine editor (likely the latter for HTML
  fidelity); pick an MIT/BSD editor component if web-based.
- Graph and Google push options that don't need a public server (both seem to need webhooks or Pub/Sub; confirm
  polling intervals and rate limits).

## Decisions log

### 2026-11-30
- Scope: email and calendar only, Outlook-level features. Contacts only for autocomplete/people picker/birthdays.
- Account types needed (from the current Electron wrapper's config): personal Microsoft (Outlook.com), Microsoft 365
  school tenant, Gmail, Google Workspace school tenant. Generic IMAP/CalDAV also supported.
- Stack: Python 3.14 + PySide6/QML, matching personal-dashboard; Rust via PyO3 allowed for hot paths (MIME parsing
  etc.) where benchmarks show a need.
- Architecture: one executable, two processes (UI + headless sync service); service is the only DB writer.
- Dashboard integration: both a shared core library and a local API served by the running client.
- Packaging: normal installers/AppImage, launches like any app, auto-updates on all platforms; packaging and update
  proven in Phase 0 before features.
- Repo: public, MIT, non-commercial.
- App name: TBD (placeholder `appname` / `AppName`); must not reference any franchise. The folder name is not the
  product name.
- UI style: original retro-futurist console design built from our own components, openly licensed fonts, no
  third-party sounds or assets.
