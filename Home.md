# HenWen 2.0

HenWen 2.0 is the next version of [HenWen](https://github.com/GooseThings/HenWen), the AllStarLink 3 node manager and kiosk. Its main change is audio: **listening and transmitting from the browser are now a real VoIP call into the node.** HenWen 1.x tapped the node's radio channel and streamed what it heard instead.

That one change brings three results:

- **Everyone shows up.** Each listener appears under Connected Nodes by callsign, in `rpt lstats`, and on the link list your node reports to its peers and to stats.allstarlink.org.
- **No self-echo.** Each call gets the node's audio minus its own voice, so you don't hear yourself after unkeying.
- **One button.** Listen opens the call, and push-to-talk works in the same call. There is no separate "Arm TX" step.

Accounts without a callsign keep the 1.x Listen and Arm TX exactly as before.

## Pages

- [[Listen and Transmit]]: what users see, PTT, Mute, and fallback to the 1.x stream
- [[Per-user SIP Setup]]: the one-time owner steps and assigning callsigns
- [[Connected Nodes and Listeners]]: how listeners appear, announcements, and known gaps
- [[Running with the ASL Web UI]]: the two setup steps, and what Manager hands over to AllStarLink's own web UI
- [[Status]]: what's done, what's next

Everything 2.0 shares with 1.x (Smart Connector, announcements, NWS alerts, map layers, accounts and 2FA) is documented on the [HenWen 1.x wiki](https://github.com/GooseThings/HenWen/wiki).

> **Current release:** [v2.0.0-beta.1](https://github.com/GooseThings/HenWen2/releases/tag/v2.0.0-beta.1), a pre-release. There is no 2.0 installer or upgrade path from 1.x yet (Phase 6), and new installs should use 1.x for now.
>
> **Updating a 2.0 checkout from v2.0.0-beta.1:** do it by hand once. The beta's Launch Updater still targets 1.x, and the repository has since moved into folders (`scripts/`, `setup/`, `henwen/`), which changed the paths the sudoers rule allows:
>
> ```bash
> cd /opt/HenWen2 && git pull --ff-only
> sudo bash scripts/provision-sudoers.sh
> sudo systemctl restart HenWen2
> ```
>
> After that, Manager's **Launch Updater** updates 2.0 in place. It resets `/opt/HenWen2` to `main`, so uncommitted changes there are lost.

## Getting help

Open an [issue](https://github.com/GooseThings/HenWen2/issues). When you report an audio problem, include the `sip-` lines from `journalctl -u HenWen2` (see [[Listen and Transmit]]).
