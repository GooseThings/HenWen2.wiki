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

- **Local only** (`localplay`): reaches the other connected AllStarLink nodes, but not this node's own RF transmitter.
- **All connected links** (`playback`): reaches this node's own transmitter too, and every linked node, including their RF equipment.

> **Know which you need before enabling this.** If this node *is* your repeater's controller, **Local only** never puts the ID on your own RF, so you probably need **All connected links**. That mode also plays your ID over whatever is linked at the time, including other stations' transmitters. No setting avoids this trade-off; it comes from how AllStarLink routes audio.
