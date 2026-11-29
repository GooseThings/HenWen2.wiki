# Weather Alerts

**Manager → Weather Alerts** (Admin and above).

HenWen polls the National Weather Service every couple of minutes for active alerts in one county or zone. For each alert of a type you watch, it creates a text-to-speech [[announcement|Announcements]] and deletes it when NWS no longer lists the alert. Tornado Warning and Severe Thunderstorm Warning are watched by default.

## Setting it up

- **Zone:** press **Detect Zone** to fill it in from the node's location, or type an NWS UGC code.
- **Alert settings:** pick the alert types, the node, the playback mode (see [[Node ID#playback-mode]]), the voice, and how often an active alert repeats. While the [[DMR Bridge]] is linked, alerts play local only so they don't go out on DMR.
- **Send Test Alert** runs the whole chain without waiting for real weather.

## How alert announcements differ

- **No quiet hours.** They ignore the quiet-hours window.
- **Max defer.** They have a **max defer** time that forces playback even if the channel hasn't gone idle, so a warning isn't held back indefinitely.
- **One alert, one announcement.** Updates to the same alert keep the same announcement, so its repeat timing isn't reset.
- **Expiry backstop.** An alert more than 30 minutes past its own expiry is removed even if NWS can't be reached.
- **Removing one by hand.** You can delete an alert from the **Currently Active** list. If NWS still lists it, it comes back on the next check.

## On the kiosk

Active alerts scroll in the weather bar. The map's **Alerts** checkbox shades the affected areas, red for warnings and amber for watches.
