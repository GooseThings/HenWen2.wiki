# Smart Connector

**Manager → Smart Connector** (Admin and above).

A connector links one of your nodes to a remote node on a schedule:

1. When the schedule comes due, it waits for your node to go idle.
2. It connects to the remote node.
3. It watches the link through a settle period.
4. It disconnects once the link has been quiet for the configured idle time.

**Schedules:** Manual only, Daily, Weekly (choose days), Bi-Weekly, Monthly, Every 2 Months, Quarterly, Yearly, and One-Time, which disables itself after firing.

**Disconnect everything first** drops whatever else is linked to your node before connecting. Its companion option decides what that covers:

- **Preserve permanent nodes:** only drops links that weren't made permanent at connect time from the kiosk.
- **Disconnect everything:** drops every link.

Each link is dropped individually, and any link that refuses to drop is logged as a warning in the journal.

Links that another connector made are kept too. If another enabled connector on the same node currently shows **Connected**, its link stays up, so two connectors can build one net (for example, 64549 and 27664 both linked to your node) whichever fires first. That link still ends on its own connector's idle time. The journal shows what was kept:

```
[CONNECTOR] Keeping 27664 on 643930: held by another Smart Connector
```

Browser listeners (the `<CALLSIGN>` rows in Connected Nodes) are never dropped by a connector. See [[Connected Nodes and Listeners]].

Before enabling a connector, run **Pre-flight Diagnostics** on the same page. It checks every AMI path the connector will use.
