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
- **The call keeps reconnecting:** repeated `sip-ws-lost` / `sip-ws-recover` lines mean the network between the browser and the node keeps dropping. Check the node's Wi-Fi with `iw dev wlp2s0 link` (use your own interface name): a signal of -70 dBm or weaker, or a low bitrate, means a weak link. Ethernet fixes it. Local browsers that reach the node through the router's public IP also add the router to the path; a local DNS entry pointing the hostname at the node's LAN address avoids that.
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
