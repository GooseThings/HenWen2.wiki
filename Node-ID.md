# Node ID

**Manager → Node ID** (Superuser and above).

Plays a station identification for FCC purposes. A monitor watches a node and fires an ID on three events:

- **Initial** (optional): when the node first keys up.
- **Interval:** every N seconds of continuous activity.
- **Final:** M seconds after the node goes idle.

One monitor per node. Several nodes can be monitored at once.

## Sounds

Each monitor holds up to three sounds:

- a **short voice ID**, which is required;
- a **long voice ID**;
- a **Morse (CW) ID**, which you can upload or generate on the page.

Each event picks which sound it plays. For example, a full voice ID on key-up and at the end, with a short CW ID on the interval. An event set to an empty slot falls back to the short ID, so the station is never left unidentified.

**Test Play** has one button per event. Test plays are logged as `Test-playing … ID`, so they can't be mistaken for the monitor firing.

## Playback mode

The same two modes apply to [[Announcements]] and [[Weather Alerts]].

- **Local only** (`localplay`): plays on this node's own transmitter. Browser listeners hear it too while nobody is talking. Linked AllStar nodes don't hear it.
- **All connected links** (`playback`): plays on this node's transmitter **and** on every linked node, including their RF equipment.

> **Local only is what an ID for this node's own RF needs.** Use **All connected links** only when the radio you need to identify is on a different node linked to this one. That mode plays your ID over whatever is linked at the time, so if another repeater is linked when it fires, your ID goes out on their RF too.

Earlier versions of this page and of the Manager had these backwards, saying Local only didn't reach this node's own RF. That was wrong: app_rpt sends `localplay` to the node's own transmitter.

### While the DMR bridge is linked

When the [[DMR Bridge]] is linked to the node (directly, or through another of your local nodes), anything set to **All connected links** plays as **Local only** instead, so it doesn't go out on the DMR talkgroup. This covers announcements, weather alerts and Node ID. The journal shows each one:

```
journalctl -u HenWen2 | grep "localplay instead of playback"
```

If HenWen can't tell whether the bridge is linked (Asterisk status missing or out of date, or `rpt.conf` unreadable), it plays Local only to be safe.

app_rpt's own built-in ID (`idrecording` in `rpt.conf`) isn't sent by HenWen, so this doesn't cover it: app_rpt plays that ID on every link, the DMR bridge included.
