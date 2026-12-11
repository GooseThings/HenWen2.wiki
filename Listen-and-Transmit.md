# Listen and Transmit

For an account that has a callsign (see [[Per-user SIP Setup]]), the kiosk's **Listen** button places a call from the browser into the node. Listen is in the **Controls** card, above Connected Nodes, along with Mute, Rec, the volume slider and the box for connecting to another node.

1. The browser asks for the microphone right away. If you refuse, you can still listen, but push-to-talk stays off.
2. A toast confirms the direct call. The PTT bar appears in the Controls card, under the volume slider, if the account may transmit.
3. **PTT:** hold the bar, or hold the Space bar. A press sends `*99` and a release sends `#`. These are app_rpt's phone-mode key and unkey commands.
4. **Mute** only silences playback in your browser. It does not unlink you.
5. Volume and the speaker picker work the same as in 1.x.

While you hold PTT, your row in Connected Nodes lights up for everyone watching the kiosk.

You won't hear yourself while keyed. The node sends each call the conference audio minus that call's own voice.

## Courtesy tone

AllStarLink plays no courtesy tone for a browser call, so HenWen plays one in the browser. The default is "Hornet", three short falling notes. Only browser listeners hear it. Nothing goes out over the air or to linked nodes.

- **When you let go of PTT**, you hear it at once.
- **When another HenWen user or a linked node unkeys**, everyone listening by call hears it when the Connected Nodes light goes out. That can be a few seconds after the actual unkey.
- **No tone** if someone hangs up or unlinks while still keyed.
- **Choosing the tone:** the menu next to **Browser CT** offers Hornet, Beep, Double beep, Dual tone, Rising, Falling, Bee-boo, Chime, Low tone, Morse K and Morse R. Picking one plays it so you can hear it, and the choice is saved in that browser.
- **Turning it off:** the **Browser CT** button in the PTT bar, next to **Audio Sources**, turns it off or on for that browser only. **Mute** also silences it, and it follows the volume slider and speaker picker.

## Audio Sources

The **Audio Sources** button in the PTT bar picks the microphone and speaker for this browser and lets you override echo cancellation, noise suppression and auto gain. **BT/Car Mic** next to it switches Android's Bluetooth or car microphone on or off. Both are saved in the browser.

A change applies to the call that is up straight away, without hanging up. With no call up, it is used the next time you press Listen or arm TX.

**Android phones: sound only from the earpiece.** On Android, Chrome picks the speaker from the microphone device, and the **Speaker (Listen)** list usually offers only "default". Open **Audio Sources** and set **Mic device** to:

- **Speakerphone** for the loudspeaker;
- **Headset earpiece** to hold the phone to your ear;
- **Bluetooth headset** for a paired headset.

Each change is logged to the journal:

```
journalctl -u HenWen2 | grep tx-mic-reapply
```

If the phone can't open the microphone with the new setting, HenWen keeps the previous one, puts it back in Audio Sources, and says so. If no microphone opens at all, the call carries on as listen-only: the PTT bar goes away so you can't key the node with no audio, and an Arm TX call is disarmed. Stop and start Listen (or arm TX) to try again.

| Line | Meaning |
|---|---|
| `tx-mic-reapply: ok` | the call switched to the new setting |
| `tx-mic-reapply: reverted` | the new setting couldn't be opened; the previous one is back in use |
| `tx-mic-reapply-lost` | no microphone could be opened; the call is listen-only, or Arm TX was disarmed |
| `tx-mic-reapply-err` | why an attempt failed |

## Setting up

Browser audio needs three things, set up once.

1. **HTTPS.** Browsers allow microphone access and WebRTC only on a secure page, so plain `http://<ip>:5000` won't do. Either run HenWen's own Apache and Let's Encrypt setup, or put any HTTPS front end in front of HenWen, such as Tailscale Serve, Cloudflare Tunnel or a reverse proxy elsewhere.

   ```bash
   sudo bash /opt/HenWen2/setup/browser-tx/setup-https.sh <hostname> <email>   # Let's Encrypt; needs ports 80 and 443 forwarded
   sudo bash /opt/HenWen2/setup/browser-tx/setup-https.sh --lan                # your own network only, self-signed
   sudo bash /opt/HenWen2/setup/browser-tx/setup-https.sh --http-only          # Apache only; you front HTTPS yourself
   ```

   If you front HTTPS yourself, the front end must also proxy the WebSocket path `/asterisk-ws`.
2. **Asterisk WebRTC setup.** This enables the Asterisk modules, adds the shared `henwen-tx` endpoint, and adds the `/asterisk-ws` proxy line to every HenWen Apache site. The Owner can press **Apply Browser TX Setup** on **Manager → TX Diagnostics**, or run it from a shell:

   ```bash
   sudo bash /opt/HenWen2/setup/browser-tx/apply.sh
   ```

   `setup/browser-tx/rollback.sh` undoes it.
3. **UDP media.** The audio travels directly over UDP 10000-10100 to the node. An HTTPS-only tunnel carries the signaling but not the audio, so those ports need a direct path, which on most home networks means a router forward.

**Manager → TX Diagnostics → Run Diagnostics** checks all of this end to end: the Apache site, the secret, the PJSIP endpoint, HTTPS, and the network and NAT checks from `setup/browser-tx/check-ports.sh`.

After that, follow [[Per-user SIP Setup]] to give accounts their own call.

## Arm TX (accounts without the call)

Accounts that don't get the call (see below) keep 1.x's two-part setup. **Listen** plays a stream of the node's audio, and **Arm TX** in the Controls card opens a separate call on the shared `henwen-tx` login, used only to transmit. Once it's armed, hold the PTT bar or the Space bar to talk.

## Fallback

If the call can't connect, HenWen starts the 1.x stream instead and shows a toast saying so. Causes include registration failing, no ICE candidate, no confirmation in time, or no audio arriving after confirmation. If the call drops unexpectedly, HenWen retries once after 3 seconds. After two failures in a short window, the page stays on the stream until it is reloaded.

If the connection to the node drops for a moment, audio keeps playing while the browser reconnects. Once it has, HenWen redials the call straight away and shows a "reconnecting audio" toast. These reconnects don't count as failures.

If the node can't be reached at all while audio is starting, for example while a phone switches between Wi-Fi and mobile data, or while the browser has paused a background tab, Listen gives up after 12 seconds with "Lost connection to the node". It then starts again on its own as soon as the page can reach the node, up to five times within ten minutes. Pressing Listen or Stop cancels this. The message "your network may be blocking the live stream" now means something else: the node answered but no audio arrived.

The call's signalling goes through a small relay on the node (`henwen-sip-ws`), which cleans text from linked nodes that would otherwise make the browser drop the connection. It's installed by browser TX setup; see [[Troubleshooting]] if listeners keep reconnecting together.

If an admin disconnects you, the kiosk shows a message and stops instead of reconnecting. You can press Listen again after a minute. If you disconnected yourself (an owner, superuser or admin pressing the X on their own row, for example to move to another computer), the message is "You disconnected your own audio" and Listen works again straight away.

Each case writes a line to the journal (`journalctl -u HenWen2 | grep sip-`):

| Line | Meaning |
|---|---|
| `sip-connected` | the call was answered |
| `sip-media ice=connected rx=… tx=…` | audio is flowing both ways |
| `sip-fallback` / `sip-nomedia` | the call failed, and the 1.x stream took over |
| `sip-stats` | periodic packet, loss and jitter figures |
| `sip-ws-lost` | the browser's connection to the node dropped mid-call |
| `sip-ws-recover after …ms` | the connection came back and the call was redialled |
| `sip-ended: Dialog Error` | the call died on a dropped connection before it could be redialled |
| `listen-retry: node unreachable for … s, try …` | Listen restarted by itself once the node could be reached again |

So far every connection has worked on STUN alone. TURN is only considered if `sip-fallback` lines start showing up.

## Who doesn't get the call

These accounts keep the 1.x Listen and Arm TX:

- accounts with no callsign;
- non-owners who can transmit, while a node lockout is active;
- every account, until the owner has run the setup in [[Per-user SIP Setup]].

## Listen-only accounts

A listen-only account with a callsign gets the direct call too, but the call can't transmit. Its Asterisk context runs AllStarLink's monitor mode (`Rpt(<node>,Pm,<CALLSIGN>)`), which ignores the PTT digits, so the account's SIP login can't key the node from the kiosk or from any other SIP client. The kiosk doesn't ask for the microphone and shows neither Arm TX nor the PTT bar, and the Space bar does nothing. The same goes for guests. Listen-only calls keep working during a node lockout.

Switching an account to or from listen-only (or changing its role) ends its live call, and the kiosk reconnects in the new mode. Turning listen-only on also changes the account's SIP secret.

HenWen only hands out a listen-only login after checking that Asterisk has actually loaded the monitor-mode context. If an Asterisk reload failed, the account gets the standard stream until a reload succeeds, and HenWen retries the reload itself, at most once a minute:

```
journalctl -u HenWen2 | grep "withholding the SIP credential"
```

## Guest listening

The owner can let visitors who aren't logged in press **Listen**: **Manager → TX Diagnostics → Guest Listening**, off by default. It needs the setup in [[Per-user SIP Setup]] and HTTPS.

- Every guest is a listen-only call (monitor mode) on one shared SIP login, so guests can't transmit.
- **At most … guests at once** caps how many guest calls the node carries (default 5, up to 50). A guest over the cap sees "Guest listening is full right now".
- A visitor can ask for a guest login 30 times a minute.
- Guests have no standard stream to fall back on, because that needs a login. If the call can't connect, Listen stops and says so.
- Turning guest listening off changes the shared secret and hangs up every guest. If Manager warns that Asterisk may still accept guest calls, save Off again to retry.

Guests show up in Connected Nodes; see [[Connected Nodes and Listeners]].
