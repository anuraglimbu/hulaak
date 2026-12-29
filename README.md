# Hulaak (हुलाक)

**Turn a spare Android phone into your own cloud SMS inbox.**

*Hulaak* is the Nepali word for the postal service. Your spare phone sits at home with a SIM card in it,
like a post office, and Hulaak delivers its messages to you wherever you are, and carries your replies back.

> **Status: early development.** Hulaak is being designed and is not usable yet. Watch or star the repo to follow along.

---

## Why

Plenty of people keep a SIM that matters but lives in a drawer or an old phone: the number your bank sends alerts to,
a second number, a local SIM while you're abroad. Reading or replying to those messages means being next to that device.

Existing options are either tied to a big platform account (Google Messages, Phone Link), only work on the local network,
or forward messages into chat apps as plain notifications without a proper conversation view.

Hulaak gives you a normal messaging app (a conversation list, threads, replies) for that SIM, from any browser or phone,
running on a server you control.

## How it works

```
   ┌──────────────────┐            ┌──────────────────┐            ┌──────────────────┐
   │       Host       │ HTTPS POST │      Server      │   HTTPS    │     Clients      │
   │ spare Android    │ ─────────► │ your VPS / home  │ ◄────────► │ web app (PWA),   │
   │ phone + SIM      │ ◄───────── │ server (Go)      │  + push    │ more later       │
   │                  │ SSE stream │                  │            │                  │
   └──────────────────┘            └──────────────────┘            └──────────────────┘
     reads & sends SMS               stores conversations            read, reply,
     reports delivery                auth, push, relays sends        start new chats
```

- The **host** app runs on the phone that holds the SIM. It uploads your existing SMS history, forwards new messages
  as they arrive, sends the messages you write, and reports when they're delivered.
- The **server** keeps your conversations, handles login, relays outgoing messages to the host and sends push notifications.
- The **clients** are what you actually use: an installable web app first, native apps possibly later.

The host only makes outgoing connections to your server. It sends messages with ordinary HTTPS requests and keeps one
Server-Sent Events stream open to receive commands, such as "send this SMS". There is no port forwarding, no VPN, and nothing
on the host's network is exposed to the internet. The details are in the [protocol specification](protocol/).

### Built for cheap hardware

Hulaak is designed for the hardware people actually have lying around:

- **Host:** old Android phones, back to Android 5.0, with as little as 1 GB of RAM. The host app is small and light on battery.
- **Server:** the cheapest VPS you can find, or a Raspberry Pi. The server is a single Go binary with an embedded SQLite
  database, aiming for around 30 MB of RAM when idle, with ARM builds available.
- **Clients:** a small web app that stays smooth on budget phones.

## Planned features

- [ ] Conversation list and threaded chat view
- [ ] Reply to conversations and start new ones
- [ ] Full history sync from the host phone
- [ ] Live updates and push notifications for new messages
- [ ] Read / unread state
- [ ] Delivery status for sent messages (sent, delivered, failed)
- [ ] Installable web app (PWA) with PIN-protected browser access
- [ ] One-time pairing for the host and for installed clients
- [ ] Contact names from the host phone's address book
- [ ] Configurable notification content per device (full text, sender only, or just "new message")
- [ ] Alert when the host phone goes offline
- [ ] Single binary / Docker image for the server

## Repository layout

| Path | What lives there |
|---|---|
| [`server/`](server/) | Backend in Go with SQLite: API, live updates, push notifications |
| [`hosts/android/`](hosts/android/) | Host app for the Android phone that holds the SIM (Kotlin) |
| [`clients/web/`](clients/web/) | Web client, installable as a PWA |
| [`protocol/`](protocol/) | Shared specification of the messages exchanged between host, server and clients |
| [`deploy/`](deploy/) | Docker Compose file, reverse proxy examples, configuration template |
| [`docs/`](docs/) | Architecture, self-hosting guide, security notes |

The layout leaves room for more clients (Android, iOS, desktop) and more host types, such as a USB LTE modem
or a single-board computer with a SIM module.

## Self-hosting

Not ready yet. The goal is simple self-hosting:

- **Server:** any small Linux machine, from a minimal VPS to a Raspberry Pi (amd64, arm64, armv7). Deploy it as one binary
  or a Docker image behind your reverse proxy of choice (nginx, Caddy, Traefik, Cloudflare and so on). No separate database
  server is needed.
- **Host:** an Android 5.0+ phone or tablet with a working SIM, kept on power and Wi-Fi or mobile data. Dual-SIM phones are supported.
- **Clients:** any modern browser.

A step-by-step guide will land in [`docs/`](docs/) once there's something to run.

## Security and privacy

Hulaak handles sensitive messages, including one-time passwords and bank alerts, so security is part of the design from the start:

- **Your server, your data.** No third-party service sits in the middle. Messages are stored only on the server you run.
- **No inbound access to the host.** The host phone connects out; it never listens for connections.
- **Authentication:** a PIN for browser access (with rate limiting and lockout), one-time pairing for the host and installed
  clients, and per-device tokens you can revoke.
- **Careful logging:** message contents are never written to logs.
- **End-to-end encryption is on the roadmap.** The protocol is designed with it in mind from day one, so the server will
  eventually store only data it can't read.

If you find a security issue, please report it privately rather than opening a public issue (details will follow in `SECURITY.md`).

## Limitations

- **Hulaak doesn't replace the messaging app on the host phone.** The phone keeps its normal default SMS app. Because of how
  Android works, marking messages as read or deleting them in Hulaak doesn't change them on the phone. Messages deleted on
  the phone are removed from Hulaak.
- **SMS only.** No MMS (pictures, group messages), RCS or calls, at least initially.
- **The host must stay online.** If the phone loses power or connectivity, new messages arrive once it's back, and sending waits.
- **iOS can't be a host.** iOS doesn't allow apps to read or send SMS. iPhones can still be clients.

## Roadmap

### v0.5: the first usable version

1. Protocol specification
2. Server: storage, authentication, host connection, client API
3. Android host app
4. Web client (PWA) with push notifications
5. Self-hosting guide and Docker image

v0.5 covers messaging end to end: history sync, live updates, replies, delivery status, device pairing with a PIN,
contact names from the host phone's address book, and an alert when the host goes offline.

### After v0.5

**Privacy and security**
- End-to-end encryption, so the server only ever stores data it can't read. The protocol reserves room for this from the start,
  so it can be added without breaking existing setups.
- Passkey sign-in (fingerprint or screen lock)
- Documented setups for running Hulaak behind an authentication proxy (Cloudflare Access, Authelia and similar)

**Contacts**
- Name any number from within Hulaak
- Use contacts from the device you're reading on (native apps), or import them (contact picker, `.vcf` files)
- CardDAV sync
- Contact photos

**Clients and hosts**
- Native Android and iOS clients
- Several host phones or SIMs in one Hulaak instance
- An optional mode where the host app becomes the phone's default SMS app, for full two-way sync of read state and deletions
- A host for USB LTE modems and single-board computers with a SIM module

**Server**
- PostgreSQL as an alternative to SQLite

## Contributing

The project is at the design stage, so ideas and feedback are very welcome. Open an issue to discuss before sending
larger pull requests. Contribution guidelines will follow in `CONTRIBUTING.md`.

## License

Hulaak is free software licensed under the [GNU Affero General Public License v3.0](LICENSE).
You can use, study, modify and share it. If you run a modified version as a network service for others,
you must make your source code available to them.
