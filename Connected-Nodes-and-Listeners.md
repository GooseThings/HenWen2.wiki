# Connected Nodes and Listeners

Every listener is a real app_rpt link, named by callsign.

## Where they appear

- `rpt lstats <node>`. The PEER column is blank, because a SIP call has no IAX peer address.
- The kiosk's **Connected Nodes** list. The row shows the callsign, with **`<node> HenWen User`** where a node's location would normally be.
- Guests (see [[Listen and Transmit]]) all share one link named after the node's callsign, such as `WE8CHZ-LISTENER`, shown as **`<node> HenWen Guest`**. Each guest adds another link with that name.
- The link list your node sends to its peers and to stats.allstarlink.org.

Listener rows don't count as node connections:

- Favorites doesn't mark a favorite as connected because of them.
- The connect and monitor buttons, and the "already connected, bridge audio?" prompt, ignore them.
- Smart Connector's "disconnect all first" leaves them alone.

## Announcements

When a listener links, the node itself says nothing as long as its telemetry is off (`telemdefault=0`). app_rpt only plays the local "connected" message when telemetry mode is 2 or higher. Disconnects are never announced for these links. **A linked peer node with its own telemetry turned on may still announce the connect.**

## Keyed light

A listener's row lights up while they hold PTT (never for a listen-only account or a guest, which can't transmit), and their key-ups are counted like a node's. app_rpt doesn't report a listener as keyed, so HenWen follows the `*99` (key) and `#` (unkey) presses Asterisk receives on each call. Every press is logged with the callsign:

```
journalctl -u HenWen2 | grep SIP-KEY
[SIP-KEY] N8GMZ keyed on 643930
[SIP-KEY] N8GMZ unkeyed on 643930 after 3.7s
```

The light follows those presses, not the transmitter. A talking listener also counts as activity for Smart Connector's idle-wait, the ID monitor and announcement timing. Listeners don't appear in Latest Activity.

## Disconnecting a listener

The owner, superusers and admins can press the **X** on a listener's row. HenWen hangs up that account's call, and for 60 seconds the listener's kiosk stops instead of reconnecting. The listener sees "An admin disconnected your audio". For other roles the X shows a lock.

Pressing the X on **your own** row is how you move from one computer to another. The browser that was listening stops with "You disconnected your own audio", and you can press Listen on either computer at once, with no 60-second wait. Kiosk pages that were open before the update need a reload first.

The **X** on the guest row hangs up **every** guest at once and holds all of them off for 60 seconds, since they share one login. To stop guests for good, turn guest listening off.

The 60-second hold only affects HenWen's own kiosk. To keep an account out for good, clear its callsign in **Manager → User Management**, which revokes its SIP login.

## How HenWen tells a listener from a node

A link named like a HenWen account's callsign counts as a listener only while that account's call into the same node is actually up. If a real AllStar node or IAX client links under a name that matches a HenWen callsign, while that account isn't listening, it's a node: it gets connect and disconnect alerts, Smart Connector's "disconnect all first" drops it, and it gets no listener label.

HenWen checks Asterisk's live calls only while such a name is linked, at most every 5 seconds, plus right away when a new one appears. After a listener hangs up, their callsign still counts as a listener for 2 minutes, so the moment between the call ending and the link vanishing isn't reported as a node disconnecting. If HenWen can't reach Asterisk to check, it goes by the name alone.

## Why not the `0` prefix?

Early builds named links `0<CALLSIGN>`. app_rpt hides any link whose name starts with `0` from lstats, from its link reports, and from stats.allstarlink.org, so nobody could see who was listening. No legal callsign starts with `0`, so the bare callsign is always safe to use. The shared 1.x Arm-TX credential still links as `0HenWen-Web` and stays hidden.
