# Stream Relay

**Manager → Stream Relay** (Owner).

The relay sends one node's live audio to [Broadcastify](https://www.broadcastify.com/), YouTube Live, or both. Each destination is turned on separately.

- **Always running.** Once on, it runs in the background whether or not anyone has the kiosk open or is recording.
- **Reconnects by itself.** If one destination drops, that destination reconnects without disturbing the other.
- **Live status.** The page shows each destination's connection state.

## YouTube

YouTube Live gets a plain RTMP push, the same mechanism OBS uses, with no Google sign-in. The video track is an audio waveform with an overlay:
- station callsign and node;
- a UTC clock;
- a website line;
- a scrolling ticker of local weather, active NWS alerts, connected nodes and the day's upcoming Smart Connector connections.

Encoding that video is the most CPU-heavy thing HenWen does. See the hardware note in [[Installation]].

## Broadcastify

The Broadcastify feed is audio only, sent to Broadcastify's Icecast-compatible ingest, and is light on CPU.

> In 2.0, the relay still takes its audio from the 1.x audio pipeline. Moving it onto the node's on-air mix is Phase 4 (see [[Status]]).

If a destination stays disconnected, see [[Troubleshooting]].
