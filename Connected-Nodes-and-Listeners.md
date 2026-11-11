# Connected Nodes and Listeners

Every listener is a real app_rpt link, named by callsign.

## Where they appear

- `rpt lstats <node>`. The PEER column is blank, because a SIP call has no IAX peer address.
- The kiosk's **Connected Nodes** list. The row shows the callsign, with **`<node> HenWen User`** where a node's location would normally be.
- The link list your node sends to its peers and to stats.allstarlink.org.

Listener rows don't count as node connections:

- Favorites doesn't mark a favorite as connected because of them.
- The connect and monitor buttons, and the "already connected, bridge audio?" prompt, ignore them.
- Smart Connector's "disconnect all first" leaves them alone.

## Announcements

When a listener links, the node itself says nothing as long as its telemetry is off (`telemdefault=0`). app_rpt only plays the local "connected" message when telemetry mode is 2 or higher. Disconnects are never announced for these links. **A linked peer node with its own telemetry turned on may still announce the connect.**

## Known gaps (being worked on)

- **No keyed light yet.** app_rpt never sets the keyed flag for a phone-mode link, even while that listener is transmitting. The node itself does key. Keyed state will come from watching the `*99` and `#` digits on each call.
- **Name collision.** A listener is recognized by name. If a real AllStar node links under a name that matches a HenWen callsign, it is labelled as a listener. The fix is to identify listeners by their live SIP call instead.
- **Disconnect** on a listener row doesn't hang up the call yet.

## Why not the `0` prefix?

Early builds named links `0<CALLSIGN>`. app_rpt hides any link whose name starts with `0` from lstats, from its link reports, and from stats.allstarlink.org, so nobody could see who was listening. No legal callsign starts with `0`, so the bare callsign is always safe to use. The shared 1.x Arm-TX credential still links as `0HenWen-Web` and stays hidden.
