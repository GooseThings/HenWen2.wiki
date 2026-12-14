# Installation

- [Requirements](#requirements)
- [Installing](#installing)
- [Commissioning a new install](#commissioning-a-new-install)
- [Does HenWen need sudo?](#does-henwen-need-sudo)
- [Updating HenWen](#updating-henwen)
- [Repairing or removing HenWen](#repairing-or-removing-henwen)

---

## Requirements

- **AllStarLink 3** with Asterisk installed and running (`systemctl status asterisk`).
- **Debian 13 (Trixie)** for editing node settings in a browser. HenWen 2.0 hands node settings to AllStarLink's ASL Web UI, which needs Debian 13. See [[Running with the ASL Web UI]].
- **Python 3** with the `venv` module.
- **Root access** for the one-time setup scripts.
- **`git`** and **`ffmpeg`**. The installer offers to install them if they're missing. `ffmpeg` is used for Announcement and Node ID uploads, recording, the 1.x Listen stream and the Stream Relay.
- **`piper-tts`** for text-to-speech Announcements. It is installed into the virtual environment from `requirements.txt`; there is no separate apt step.
- **`sudo`** is recommended, not required. See [Does HenWen need sudo?](#does-henwen-need-sudo)

**Hardware:** a Raspberry Pi 4 (4GB) or any x86-64 machine with 2 or more cores. The Pi Zero 2 W that HenWen 1.x supported is no longer supported.

In 2.0, every listener is a call into the node, so audio cost now grows with the number of listeners. **How many listeners a given machine can carry has not been measured yet.** That is Phase 6 (see [[Status]]). The Stream Relay's YouTube target encodes live video and is the heaviest single feature.

---

## Installing

Set up AllStarLink 3 and your node first (for example with `sudo asl-menu`). Then, on the node:

```bash
git clone https://github.com/GooseThings/HenWen2.git
cd HenWen2
sudo bash scripts/install.sh
```

The installer:

- checks the machine first, and stops without changing anything if HenWen 1.x or 2.0 is already installed, if `/opt/HenWen2` is left over from an earlier attempt, or if AllStarLink 3 isn't there. Each refusal says what to do instead.
- installs HenWen as a git checkout at `/opt/HenWen2`, so **Launch Updater** can update it. The folder is owned by root; the service runs as `asterisk` and only reads it.
- creates the `HenWen2` service with its own database, `/etc/asterisk/henwen2.db`, and a random secret key.
- sets up the AMI user, the sudo rule and the firewall port, and Apache where it's installed.
- waits until HenWen actually answers, then prints the address to open. If HenWen doesn't come up, it prints the last log lines instead.

**HenWen 1.x is installed?** 2.0 can't upgrade it yet; a migration is planned for Phase 6 (see [[Status]]). To replace 1.x with a fresh 2.0, remove 1.x first with `sudo bash /opt/HenWen/scripts/uninstall.sh --keep-data`, then run the installer. 2.0 starts with an empty database, so you create a new Owner. The 1.x database is left untouched.

---

## Commissioning a new install

### 1. Create the owner account

Open the address the installer printed (for example `http://YOUR_NODE_IP:5000`). Until an account exists, every page sends you to **Create the Owner account**. **Do this straight away:** whoever opens the page first becomes the Owner. Usernames are 2 to 32 letters, digits, `.`, `_` or `-`. The password needs at least 8 characters, and passwords known from data breaches are refused. It's stored only as a salted hash and can't be recovered.

After that, the Manager dashboard shows a **Getting Started** checklist for the Owner and Superusers. It marks each step below as done or not, says which are required and which are optional, and links to the page or gives the command for each. **Check again** refreshes it; **Hide** shrinks it to one line.

If the page instead says **HenWen can't open its database**, the `asterisk` user can't write `/etc/asterisk`. Fix the folder's ownership, then `sudo systemctl restart HenWen2`.

### 2. Give HenWen its own AMI user

HenWen talks to Asterisk over AMI as its own `[henwen]` user, never `[admin]`. The ASL Web UI rewrites `[admin]`'s secret.

```bash
sudo bash /opt/HenWen2/scripts/ami-setup.sh
```

The script adds this stanza to `/etc/asterisk/manager.conf` (with a generated secret), writes `AMI_USER`/`AMI_SECRET` into the service file, and tests the login:

```ini
[henwen]
secret = <generated>
read = system,call,log,verbose,command,agent,user,config,dtmf,reporting,cdr,dialplan
write = system,call,log,verbose,command,agent,user,config,dtmf,reporting,cdr,dialplan
deny = 0.0.0.0/0.0.0.0
permit = 127.0.0.1/255.255.255.255
```

Then check it in **Manager → AMI Diagnostics → Run Test**. Every check should be green. A failed check prints the fix.

### 3. Rotate the secret key

`SECRET_KEY` signs session cookies, and the template ships a placeholder. Go to **Manager → System Settings** and press **Generate & Apply New Key**. HenWen writes the key into `/etc/systemd/system/HenWen2.service` and restarts. The Dashboard shows a warning until this is done.

The same page's **Network Ports** card (superuser and above) changes the web port and the AMI port. Changing the AMI port also updates `manager.conf`. After changing the web port, open the new URL yourself, because the old one stops answering.

### 4. Node settings

HenWen 2.0 no longer edits node settings. Use the ASL Web UI, which HenWen can serve on its own site: see [[Running with the ASL Web UI]]. Macros and schedules stay in Manager, and the Dashboard's **Reload rpt.conf** (`rpt restart`) and **Restart Asterisk** buttons remain.

### 5. Optional: browser listen and transmit

See [[Listen and Transmit]] for HTTPS and the browser TX setup, then [[Per-user SIP Setup]] to give accounts their own call.

---

## Does HenWen need sudo?

Not to run. The kiosk, node status, connect/disconnect, listening, recording, announcements, Smart Connector and the rest all work without it.

The service runs unprivileged as the `asterisk` user. A few Manager buttons need root, and they reach it through one narrowly scoped passwordless rule, `/etc/sudoers.d/henwen-systemctl`, written by `scripts/provision-sudoers.sh`. It allows exactly these commands:

| Command | What it powers |
|---|---|
| `systemctl restart asterisk` | Restart Asterisk |
| `systemctl restart HenWen2` | restarting HenWen after a key or port change |
| `systemctl daemon-reload` | applying unit-file changes |
| `scripts/rotate_secret_key.sh` | System Settings → Generate & Apply New Key |
| `scripts/update_service_ports.sh` | System Settings → Network Ports |
| `systemd-run … scripts/update.sh` | Launch Updater |
| `scripts/asl-asterisk-update.sh check` | Asterisk Updates → Check |
| `setup/browser-tx/apply.sh` | TX Diagnostics → Apply Browser TX Setup |
| `setup/sip-users/apply.sh` | the Per-user SIP card on TX Diagnostics |
| `setup/ws-audio/apply.sh`, `setup/audiosocket-tap/apply.sh` | the 1.x low-latency audio setup buttons |
| `setup/dvswitch/apply.sh` | Manager → DVSwitch |

The paths are absolute (`/opt/HenWen2/...`), because sudo matches the literal path. To install or refresh the rule:

```bash
sudo bash /opt/HenWen2/scripts/provision-sudoers.sh
```

Without `sudo` installed, the script says so and skips the rule; those buttons then fail, and you do the same jobs from a root shell, for example `systemctl restart HenWen2`.

---

## Updating HenWen

Code lives in `/opt/HenWen2`. Configuration and data live elsewhere and are not touched by an update:

- AMI credentials, `SECRET_KEY` and paths: `/etc/systemd/system/HenWen2.service`
- users, favorites, connectors, announcements and settings: the SQLite database (`DB_PATH`; production uses `/etc/asterisk/henwen2.db`)
- rpt.conf backups: `/etc/asterisk/rpt_backups/`
- recordings: `/var/lib/asterisk/henwen_recordings/`

The database schema migrates itself at startup.

### Launch Updater

Superusers see a bar in Manager when a newer release is published on GitHub (checked daily). **Launch Updater** fetches `main` from the HenWen2 repository, hard-resets `/opt/HenWen2` to it, installs `requirements.txt`, checks that `app.py` compiles (rolling back if not), re-runs `scripts/provision-sudoers.sh`, and restarts `HenWen2`. It runs as its own systemd unit, so the restart cannot cut it off.

Because it hard-resets the checkout, **anything uncommitted in `/opt/HenWen2` is lost.** It does not touch Apache, HTTPS or Asterisk configuration.

### By hand

```bash
cd /opt/HenWen2 && git pull --ff-only
sudo ./venv/bin/pip install -r requirements.txt     # when requirements.txt changed
sudo bash scripts/provision-sudoers.sh             # when a script moved or the rule changed
sudo systemctl restart HenWen2
```

**From v2.0.0-beta.1, update by hand once.** That release's Launch Updater still targets 1.x, and the repository has since been reorganized into folders, which changed the paths in the sudoers rule. After this one manual update, Launch Updater works.

Afterwards, run **Manager → AMI Diagnostics** and hard-refresh the browser (Ctrl-Shift-R).

See [Releases](https://github.com/GooseThings/HenWen2/releases) and [CHANGELOG.md](https://github.com/GooseThings/HenWen2/blob/main/CHANGELOG.md) for what changed.

---

## Repairing or removing HenWen

To redo the system steps (packages, folders, permissions, the sudo rule, the AMI user) without touching HenWen's code, service settings or accounts:

```bash
sudo bash /opt/HenWen2/scripts/install.sh --reinstall
```

To remove HenWen:

```bash
sudo bash /opt/HenWen2/scripts/uninstall.sh              # asks whether to delete accounts and data
sudo bash /opt/HenWen2/scripts/uninstall.sh --purge      # delete them, no prompt
sudo bash /opt/HenWen2/scripts/uninstall.sh --keep-data  # keep them, no prompt
```

It removes the service, `/opt/HenWen2`, the SIP WebSocket relay, the sudo rule and the journald cap. It leaves `rpt.conf`, Apache vhosts and certificates, and any HenWen 1.x install alone. If you used browser transmit, run `sudo bash /opt/HenWen2/setup/browser-tx/rollback.sh` first to remove its Asterisk endpoint.
