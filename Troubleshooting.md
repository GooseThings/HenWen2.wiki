# Troubleshooting

## The service won't start

```bash
systemctl status HenWen2
journalctl -u HenWen2 -n 50
```

## Can't reach the web UI

- **Service:** confirm it's running with `systemctl status HenWen2`.
- **Port:** confirm it's listening with `ss -tlnp | grep 5000` (or your configured `PORT`). Check that no firewall blocks it.
- **On the node itself:** try `http://127.0.0.1:5000`.

## AMI login failed

- **Credentials:** `AMI_USER` and `AMI_SECRET` in `/etc/systemd/system/HenWen2.service` must match the `[henwen]` stanza in `/etc/asterisk/manager.conf`. Re-running `sudo bash /opt/HenWen2/scripts/ami-setup.sh` fixes both.
- **`[admin]` warning:** Manager → AMI Diagnostics warns if HenWen is still logging in as `[admin]`. The ASL Web UI can change that user's secret and lock HenWen out.
- **AMI enabled:** `manager.conf`'s `[general]` must have `enabled = yes`, and Asterisk must be running (`systemctl status asterisk`).
- **Full report:** **Manager → AMI Diagnostics → Run Test** prints a fix for each failed check.

## A Manager button fails with a sudo or permission error

Restart Asterisk, Generate & Apply New Key, Network Ports, Launch Updater, Asterisk Updates → Check and the Apply buttons all run through the sudoers rule. Refresh it, and check it lists `/opt/HenWen2/scripts/...` and `/opt/HenWen2/setup/...` paths:

```bash
sudo bash /opt/HenWen2/scripts/provision-sudoers.sh
sudo cat /etc/sudoers.d/henwen-systemctl
```

See [Does HenWen need sudo?](Installation#does-henwen-need-sudo).

## Connect or disconnect does nothing

- **AMI:** confirm the AMI test passes first.
- **Node number:** confirm the node appears in the local node list. It must have a stanza in `rpt.conf` with an `rxchannel`.
- **User accounts:** a User account may hold one connection at a time. While a node lockout is active, everyone but the Owner is read-only.

## Listen

- **Accounts with a callsign** get a direct call. If it falls back to the 1.x stream, the reason is in the journal: `journalctl -u HenWen2 | grep sip-`. See [[Listen and Transmit]].
- **The call keeps reconnecting:** repeated `sip-ws-lost` / `sip-ws-recover` lines, especially from several listeners at the same second, usually mean a linked node sent app_rpt text that isn't valid UTF-8 (the DVSwitch bridge's DMR caller data, for example), and the browser closed its connection. Browser TX setup installs the `henwen-sip-ws` relay to clean that text. Check **Manager → TX Diagnostics → SIP WebSocket relay**; if it warns, run **Apply Browser TX Setup**, and if it fails, run `sudo systemctl restart henwen-sip-ws` and read `journalctl -u henwen-sip-ws`. Drops from a single listener only point to that listener's network instead.
- **Android phone plays only through the earpiece:** open **Audio Sources** in the PTT bar and set **Mic device** to "Speakerphone". On Android the microphone device also picks the speaker, and the change applies to the live call. See [[Listen and Transmit]].
- **"Lost connection to the node":** the browser couldn't reach the node while audio was starting, usually because a phone was switching between Wi-Fi and mobile data or its screen was off. Audio comes back on its own once the node can be reached; `journalctl -u HenWen2 | grep listen-retry` shows when. If it keeps happening on a phone, keep it on one network (turn off Android's switch to mobile data) and keep the screen on.
- **"Your network may be blocking the live stream":** the node answered but no audio arrived. That points to a firewall or network blocking the stream; try a different connection.
- **No sound on the 1.x stream:** check that MixMonitor is loaded with `asterisk -rx "module show like mixmonitor"`. **Manager → RX Diagnostics** (Owner) checks the low-latency path.

## The TX button or PTT bar doesn't appear

- **Secure page:** it appears only for logged-in sessions on a secure page (`https://`), and only once the browser TX setup has been done.
- **Diagnostics:** run **Manager → TX Diagnostics → Run Diagnostics**. See [[Listen and Transmit]] for the setup.

## Uploads fail (Announcements, Node ID)

`ffmpeg` is required. Check with `ffmpeg -version`, and install it with `sudo apt install ffmpeg` if missing.

## No Rec button

The account needs **Can record** in **Manager → User Management**. No role implies it, the Owner's included. `ffmpeg` is required too.

## Stream Relay shows a destination as disconnected

- **Settings:** check the node number and the Broadcastify or YouTube credentials on **Manager → Stream Relay**.
- **Brief drops:** a destination reconnects on its own, usually within about 15 seconds.
- **Persistent drops:** if it stays down, watch its retries with `journalctl -u HenWen2 -f | grep STREAM-RELAY`.

## Text-to-speech fails ("piper: command not found")

A restart doesn't install new Python dependencies. Run:

```bash
cd /opt/HenWen2 && sudo ./venv/bin/pip install -r requirements.txt
sudo systemctl restart HenWen2
sudo -u asterisk /opt/HenWen2/venv/bin/piper --help    # should print usage
```

## DMR bridge audio is too loud or too quiet

Use **Manager → DVSwitch → Audio Levels** (Owner). **AllStar → DMR** sets how loud the node sounds on DMR, and **DMR → AllStar** sets how loud DMR callers sound on the node. A browser operator needing their mic much lower on the bridge than on analog nodes means the AllStar → DMR gain is too high. The default is 0.35. See [[DMR Bridge]].

## The DMR bridge stopped and didn't come back

Run `systemctl status stfu`. If it's retrying (active, or "activating" between tries), BrandMeister is unreachable and the bridge will reconnect by itself when it answers. If it's failed with exit code 251 or 253, the problem is on this box and needs fixing first. See [[DMR Bridge#if-the-bridge-drops]].
