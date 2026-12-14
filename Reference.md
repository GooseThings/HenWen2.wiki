# Reference

- [Environment variables](#environment-variables)
- [File structure](#file-structure)

---

## Environment variables

All settings are `Environment=` lines in `/etc/systemd/system/HenWen2.service`. After editing it:

```bash
sudo systemctl daemon-reload && sudo systemctl restart HenWen2
```

The defaults below are the code's own. The production service file overrides some of them; for example, it sets `DB_PATH=/etc/asterisk/henwen2.db`.

### Asterisk and AMI

| Variable | Default | Description |
|---|---|---|
| `AMI_USER` | *(none)* | AMI user. `scripts/ami-setup.sh` sets it to `henwen`. |
| `AMI_SECRET` | *(none)* | AMI secret, matching `manager.conf`. |
| `AMI_HOST` | `127.0.0.1` | Asterisk host. |
| `AMI_PORT` | `5038` | AMI port. Also settable on **System Settings → Network Ports**, which keeps `manager.conf` in step. |
| `AMI_POLL_INTERVAL` | `1.0` | Seconds between AMI status polls. |
| `AMI_CACHE_TTL` | `10.0` | Seconds before the AMI status cache counts as stale. |
| `RPT_CONF_PATH` | `/etc/asterisk/rpt.conf` | rpt.conf. |
| `MANAGER_CONF` | `/etc/asterisk/manager.conf` | manager.conf. |
| `BACKUP_DIR` | `/etc/asterisk/rpt_backups` | Automatic rpt.conf backups made when HenWen saves macros or schedules. |
| `ASTERISK_LOG_PATH` | `/var/log/asterisk/messages.log` | Asterisk's log. HenWen reads it for the DNS-health alert and the log-size check, and shows its tail to superusers in Manager. |

### Data and paths

| Variable | Default | Description |
|---|---|---|
| `DB_PATH` | `/etc/asterisk/henwen.db` | SQLite database: users, favorites, connectors, announcements, settings. |
| `SOUNDS_DIR` | `/usr/share/asterisk/sounds/henwen` | Uploaded and generated audio for Announcements and Node ID. |
| `TTS_VOICES_DIR` | `/var/lib/asterisk/henwen_tts_voices` | Downloaded Piper voices. |
| `PIPER_BIN` | the virtual environment's `piper` | Override the Piper executable. |
| `RECORDINGS_DIR` | `/var/lib/asterisk/henwen_recordings` | Saved recordings. |
| `KIOSK_LOGO_DIR` | `/var/lib/asterisk/henwen_kiosk_logo` | The uploaded kiosk logo. |

### Web server and sessions

| Variable | Default | Description |
|---|---|---|
| `PORT` | `5000` | Web port. Change it on **System Settings → Network Ports**, which also updates gunicorn's `--bind`; editing only this line has no effect under gunicorn. |
| `HOST` | `0.0.0.0` | Bind address. |
| `SECRET_KEY` | `henwen-change-me` | Signs session cookies. Rotate it on **System Settings**. |
| `SECURE_COOKIES` | `false` | Cookies are already `Secure` on any request that arrives over HTTPS. Set `true` to force it on plain HTTP too. |
| `SESSION_IDLE_TIMEOUT` | `1800` | Seconds of inactivity before logout. `0` disables. |
| `LOGIN_LOG_RETENTION_DAYS` | `90` | Days the Login Log keeps an entry. |
| `LOGIN_LOG_MAX_ROWS` | `5000` | Most entries the Login Log keeps. |
| `PASSWORD_PEPPER` | *(empty, off)* | An optional extra secret mixed into password hashes. Existing accounts are re-hashed at their next login. |
| `SERVICE_NAME` | `HenWen2` | The systemd unit HenWen restarts after a key or port change. |
| `SERVICE_FILE_PATH` | `/etc/systemd/system/<SERVICE_NAME>.service` | The unit file those changes edit. |
| `LOG_LEVEL` | `INFO` | `INFO` or `DEBUG`. |

### Browser audio

| Variable | Default | Description |
|---|---|---|
| `TX_SECRET_PATH` | `/etc/asterisk/henwen-tx.secret` | Secret for the shared `henwen-tx` login used by Arm TX, written by `setup/browser-tx/apply.sh`. Without it, Arm TX is hidden. |
| `TX_SIP_USER` | `henwen-tx` | The shared SIP login's user name. |
| `TX_WS_PATH` | `/asterisk-ws` | The path Apache proxies to Asterisk's WebSocket. |
| `SIP_USERS_CONF` | `/etc/asterisk/custom/henwen-sip-users.conf` | Generated per-user PJSIP endpoints. |
| `SIP_USERS_DIALPLAN` | `/etc/asterisk/custom/henwen-sip-users-dialplan.conf` | Generated per-user dialplan. |
| `AUDIO_WS_PORT` | `8098` | Port of the 1.x low-latency audio WebSocket (`henwen/audio_ws_relay.py`). |
| `AUDIO_WS_RELAY_PORT` | `8099` | Its internal audio input port. |
| `TAP_CHANNEL_TECHS` | `simpleusb` | Channel types the 1.x AudioSocket tap may spy on. |
| `AUDIO_RELAY_DEBUG` | *(unset)* | `1` logs `henwen/audio_relay.py`'s frame pacing in detail. |
| `HENWEN_APACHE_SITES_DIR` | `/etc/apache2/sites-enabled` | Where HenWen looks for its Apache sites. |

### Outside services

| Variable | Default | Description |
|---|---|---|
| `FAVORITES_POLL_INTERVAL` | `180.0` | Seconds between favorite-node status polls of stats.allstarlink.org. |
| `FAVSTATS_SLICE_SIZE` | `20` | Favorites polled per cycle. A longer list rotates. |
| `APRS_IS_HOST` | `rotate.aprs2.net` | APRS-IS server for the map's APRS layer. |
| `APRS_IS_PORT` | `14580` | APRS-IS port. |
| `APRS_IS_PASSCODE` | `-1` | Receive-only passcode. HenWen never transmits to APRS-IS. |

---

## File structure

```
HenWen2/
├── app.py                 Flask app: routes, AMI client, background threads, SQLite schema
├── templates/             status.html (kiosk), henwen-manager.html (Manager), login and
│                          account pages, status-accessible.html
├── static/                kiosk/Manager assets; vendor/ holds the bundled JsSIP
├── henwen/                standalone Python modules (on sys.path, not a package)
│   ├── recording.py       in-browser recording pipeline
│   ├── stream_relay.py    Broadcastify / YouTube Live relay
│   ├── irc_relay.py       IRC chat bridge client
│   ├── leak_monitor.py    resource-leak checks
│   ├── meshtastic_mqtt.py + meshtastic_proto/   Meshtastic decoding
│   ├── audio_relay.py     1.x Listen: paces node audio into 20ms frames (subprocess)
│   └── audio_ws_relay.py  1.x low-latency Listen WebSocket server (subprocess)
├── scripts/               install, update and maintenance
│   ├── update.sh          Launch Updater
│   ├── provision-sudoers.sh   writes /etc/sudoers.d/henwen-systemctl
│   ├── ami-setup.sh       creates HenWen's [henwen] AMI user
│   ├── rotate_secret_key.sh, update_service_ports.sh, asl-asterisk-update.sh
│   ├── apache-common.sh   shared Apache helpers for the setup scripts
│   └── install.sh, install-preflight.sh, uninstall.sh   the 2.0 installer and uninstaller
├── setup/                 one-time Asterisk/Apache setup, each with apply.sh, rollback.sh, README
│   ├── browser-tx/        HTTPS (setup-https.sh), WebRTC endpoint, check-ports.sh
│   ├── sip-users/         per-user SIP includes, check-register.py
│   ├── asl-web-ui/        serve the ASL Web UI on HenWen's site
│   ├── dvswitch/          DMR bridge
│   ├── ws-audio/          1.x low-latency Listen proxy
│   └── audiosocket-tap/   1.x low-latency audio tap
├── systemd/HenWen.service unit template (1.x-named until Phase 6)
├── docs/                  design notes, the 2.0 playbook, images
├── tests/                 pytest suite
├── requirements.txt, requirements-dev.txt
└── README.md, CHANGELOG.md, CLAUDE.md, LICENSE
```
