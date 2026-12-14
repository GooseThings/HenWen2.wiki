# Status Board and Accounts

- [Using the Status Board](#using-the-status-board)
- [Roles](#roles)
- [Per-account options](#per-account-options)
- [Node Lockout](#node-lockout)

---

## Using the Status Board

The Status Board (the kiosk) is at `/` (also `/status`). Anyone can view it without logging in. It's built for a TV or a dedicated display: open it and press F11, or use **Fullscreen** in the header menu.

**Header.** The node's health light glows behind the logo: a green pulse when the node is online, solid red when it is offline. Next to it are the node's number, callsign and location. Every other header action is an item in one menu, the same on desktop and phone: Search, Net Schedule, Chat, Edit Layout, Hidden Panels, Light Theme, Fullscreen, Accessible View, Manager, Account and Login/Logout. Items that need a login or a role only appear when they apply.

**Panels.**

- **Controls:** Listen, Mute, Rec, volume, the PTT bar while transmitting, and the connect form (Node #, Connect, Monitor, Fav). See [[Listen and Transmit]].
- **Connected Nodes:** each link with a keyed-activity timeline. Browser listeners appear here by callsign, as described in [[Connected Nodes and Listeners]].
- **Network Map:** the network map, with optional overlays.
  - **Radar:** NEXRAD reflectivity.
  - **Alerts:** active NWS alert areas.
  - **APRS:** stations near the node. It needs a callsign saved once under **Manager → Kiosk Settings**.
  - **ISS:** the station's position and upcoming passes.
- **Latest Activity, Favorites, Chat, Meshtastic:** the rest of the board.
- **Weather bar:** a weather bar with grayline and moon phase, and a net reminder bar driven by **Net Schedule**. A net can name a node number (digits only, or left blank); its reminder then connects to that node when clicked.
- **Parrot mode warning:** while parrot mode is on for a node (DTMF `cop 21`, or `parrot = 1` in rpt.conf), a yellow bar tells everyone that anything they transmit is played back over the air. It's on the Accessible View too. See [Parrot mode](#parrot-mode) below.

**Layout.** On desktop, **Edit Layout** lets you drag, resize, collapse or hide panels. Dropping a panel on the dashboard's outer edge makes a new column or row. The layout is saved per browser. Phones use a fixed stacked layout.

**Accessible View** (`/accessible`) is a plain, screen-reader-friendly version of the board without the map or live audio.

**Manager** opens in a new tab, so a kiosk display keeps running. The footer shows how many people are logged in, plus CPU, RAM, disk and the worst network jitter across the node's remote links.

Map, theme, clock and pin settings are under **Manager → Kiosk Settings**.

---

## Roles

Accounts are managed under **Manager → User Management**. There are four roles.

| | User (Kiosk) | Admin | Superuser | Owner |
|---|:-:|:-:|:-:|:-:|
| View the kiosk; connect, disconnect, listen, transmit, chat, favorites | ✓ | ✓ | ✓ | ✓ |
| Change own password and two-factor authentication (**Account** in the header menu) | ✓ | ✓ | ✓ | ✓ |
| Manager: Dashboard, Node Control, macros and schedules, Announcements, Smart Connector, Alerts, Weather Alerts, Recordings, Conn. History, AMI and TX Diagnostics, Kiosk Settings | | ✓ | ✓ | ✓ |
| DTMF Control: the safe functions | | ✓ | ✓ | ✓ |
| Create User accounts and User invites | | ✓ | ✓ | ✓ |
| DTMF Control: every function | | | ✓ | ✓ |
| Node ID, Node Access | | | ✓ | ✓ |
| System Settings: secret key and network ports; Launch Updater | | | ✓ | ✓ |
| Create Admin and Superuser accounts and invites, delete accounts, reset another account's 2FA | | | ✓ | ✓ |
| Node Lockout, Kiosk Banner, Login Log | | | | ✓ |
| Recording Settings, Stream Relay, DVSwitch ([[DMR Bridge]]), Meshtastic, Discord Relay, IRC Relay | | | | ✓ |
| Asterisk Updates, RX audio settings and RX Diagnostics | | | | ✓ |
| The one-time setup buttons (browser TX, per-user SIP, low-latency audio) | | | | ✓ |

A User account may hold only one connection at a time. Every account that exists was created by an Admin or above, so any account can transmit unless it is marked **Listen only** (below).

**Changing a role takes effect at once.** Saving a new role signs that person out everywhere they are logged in, so a demoted account can't keep using its old powers in a session that was already open. They sign in again with the new role. Changing your own role keeps you signed in, with the new role.

**There is always an Owner.** The last Owner account can't be demoted or deleted ("Cannot change the last owner account."). Promote another account to Owner first. Without this, a node with no Owner and no Superuser would show the first-run **Create Account** screen to any visitor.

---

## Per-account options

Set these in **Manager → User Management**:

- **Callsign:** gives the account its own SIP login, so Listen becomes a direct call into the node. See [[Per-user SIP Setup]].
- **Restrict disconnect** (User accounts): the account can listen, transmit and make the first connection, but can never disconnect a node. The kiosk shows a locked disconnect button. This is checked on the server against the account's current setting.
- **Listen only (no RF)** (User accounts): for unlicensed users. The account can connect and disconnect nodes like any User account, but never transmit. With a callsign, its Listen is a direct call that Asterisk itself keeps from transmitting; see [[Listen and Transmit]].
- **Can record:** shows the Record button and **My Recordings**. This flag is never implied by a role, the Owner included. See [[Recording]].
- **Favorites:** a list of nodes for quick connecting from the kiosk.

---

## Invite links

Instead of creating an account and choosing its password yourself, click **+ Invite** in **Manager → User Management**. Pick the role, the same per-account options as above, and how long the link stays valid: **1 day** (the default), **3 days**, **7 days**, **30 days** or **Never expires**. Then click **Create Invite** and give the one-time link to the person yourself. They choose their own username and password when they open it, so nobody else ever knows the password.

A link works once. Unused invites are listed under **Pending Invites** with their expiry date, or **Never** for one that doesn't expire. **Revoke** stops a link from working. A never-expiring link stays valid until someone uses it or you revoke it, so revoke any you no longer need. Admins can invite User accounts only; Superusers and Owners can invite any role up to their own.

---

## Login Log

**Manager → Login Log** (Owner only) lists every sign-in, failed attempt, wrong 2FA code, attempt while an account was locked out, and logout, newest first. Each entry shows the time, the username as it was typed, the result, the visitor's IP address, where they signed in (login page, kiosk, 2FA, first-run setup) and their browser. Hover the browser to see the full User-Agent.

- **Failures only** hides successful sign-ins and logouts. The header counts failures in the last 24 hours.
- A failed attempt on a username that has no account is marked **(no such account)**. Only this page says so: the login page gives the same "Invalid username or password" either way, so it can't be used to discover usernames.
- Entries are kept for 90 days or 5000 entries, whichever is fewer (`LOGIN_LOG_RETENTION_DAYS`, `LOGIN_LOG_MAX_ROWS`; see [[Reference]]).
- Attempts stopped by the per-address rate limit (10 a minute, 50 an hour) never reach the login check, so they aren't listed.

The same events are still written to the journal:

```
journalctl -u HenWen2 | grep '\[AUTH\]'
[2026-12-11 20:40:02] [WARN] [AUTH] Failed login attempt for 'admin'
[2026-12-11 20:40:15] [INFO] [AUTH] Login: 'N8GMZ' (role=owner)
```

---

## Parrot mode

Parrot mode records each transmission and plays it back over the air. It's handy for checking your own audio, and easy to forget to turn off. HenWen reads the node's actual state from Asterisk every 15 seconds, so it also catches parrot mode turned on by a DTMF command from a radio.

While it's on:

- the Status Board and Accessible View show a warning to everyone, and
- every Manager page shows a bar for Admins and above, with a **Turn off (cop 22)** button.

If a node's rpt.conf stanza has `parrot = 1` (always on), cop 22 can't turn it off, and the bar says so. Set it to `0` in the ASL Web UI instead.

---

## Node Lockout

Under **Manager → Node Control → Node Lockout**, an Owner can lock any local node. While a node is locked, every other role, Admin and Superuser included, is read-only across the whole system. Pages still load, but anything that changes state is refused with "Locked by the node owner". Chat stays open. The kiosk header shows a **LOCKED** badge (a padlock on narrow screens) next to the node number until an Owner unlocks the node.
