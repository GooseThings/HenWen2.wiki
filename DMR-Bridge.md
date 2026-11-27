# DMR Bridge

**Manager → DVSwitch** (Owner).

The DVSwitch bridge links the node to a DMR network (BrandMeister, TGIF, or a custom one) through Analog_Bridge. Guided setup, networks and talkgroups are covered in [`setup/dvswitch/README.md`](https://github.com/GooseThings/HenWen2/blob/main/setup/dvswitch/README.md). This page covers the audio levels.

## Audio levels

The **Audio Levels** card has one group for each direction:

| Group | What it changes | Analog_Bridge keys | Default |
|---|---|---|---|
| **AllStar → DMR** | how loud the node sounds to DMR listeners | `tlvAudio`, `tlvGain` | Gain, 0.35 |
| **DMR → AllStar** | how loud DMR callers sound on the node | `usrpAudio`, `usrpGain`, `usrpAGC` | Gain, 1.50 |

Each group has a **mode** and a **gain**:

- **Gain** multiplies the audio by the number you set. Below 1 is quieter and above 1 is louder. The range is 0.05 to 5.0.
- **Unity** passes the audio through unchanged.
- **BPF** (AllStar → DMR only) applies a band-pass filter before the encoder.
- **AGC** (DMR → AllStar only) evens out loud and quiet DMR callers automatically. Choosing it shows three more fields: threshold (dB), slope (dB) and decay (ms). The defaults are −20, 10 and 100.

**Running now**, under each gain, is the value the bridge is actually using, read back from the bridge itself.

**Apply Audio Levels** saves the values, applies them to the running bridge straight away, and writes them to `Analog_Bridge.ini` so they survive a restart. The bridge isn't restarted, so the talkgroup you're tuned to stays. The previous ini is kept as `Analog_Bridge.ini.bak-henwen-audio`.

The full **Save** for the page includes these values as well.

### Setting the levels

Change one direction at a time, in small steps (0.05 to 0.1), and listen after each change.

- **Your audio is too loud on DMR:** you need your mic much lower on the bridge than on analog nodes, or DMR listeners say you're distorted. Lower the **AllStar → DMR** gain.
- **Your audio is too quiet on DMR:** raise the **AllStar → DMR** gain.
- **DMR callers are too loud or too quiet on the node:** adjust the **DMR → AllStar** gain. If some callers are loud and others quiet, try **AGC**.

The software AMBE encoder is hot at unity, which is why AllStar → DMR defaults to 0.35. HenWen versions before PR #55 set both gains to 1.0 during guided setup. On those installs, AllStar → DMR is about three times too loud until you lower it.

### Checking it worked

After **Apply Audio Levels**, the Analog_Bridge log shows each setting being accepted:

```
journalctl -u analog_bridge --since "-1min"
```

If the page reports that the live update or the ini write failed, the reason is in the HenWen log:

```
journalctl -u HenWen2 --since "-5min" | grep -i dvswitch
```

See also [[Troubleshooting]].
