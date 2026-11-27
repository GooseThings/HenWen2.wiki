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

So far every connection has worked on STUN alone. TURN is only considered if `sip-fallback` lines start showing up.

## Who doesn't get the call

These accounts keep the 1.x Listen and Arm TX:

- accounts with no callsign;
- listen-only accounts (enforcing listen-only inside a call is still to come);
- non-owners while a node lockout is active;
- every account, until the owner has run the setup in [[Per-user SIP Setup]].
