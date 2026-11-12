# Running with the ASL Web UI

AllStarLink's `asl-web-ui` package is a browser admin UI for an ASL3 node. It ships with `asl3-appliance` 3.0.0, so an ordinary `apt upgrade` can install it on a HenWen box. Part of it does what HenWen Manager does. HenWen keeps the live side (links, audio, schedules, IDs, accounts) and hands node configuration over to it. The reasoning is in [`docs/ASL-WEB-UI-PLAN.md`](https://github.com/GooseThings/HenWen2/blob/main/docs/ASL-WEB-UI-PLAN.md).

## One-time setup

Do both steps on any HenWen box, before or after the ASL Web UI is installed.

### 1. Give HenWen its own AMI user

```bash
sudo bash /opt/HenWen2/ami-setup.sh
```

HenWen used to log into Asterisk as `admin`. The ASL Web UI's **Asterisk > Settings > AMI Secret** changes that user's secret and tells only Allmon3, which would disconnect HenWen. The script adds a `[henwen]` user to `manager.conf` (loopback only, `[admin]` untouched, `manager.conf` backed up first), tests the login, and only then points the service at it. If the login fails, the service keeps the credentials it has.

Until this is done, **Manager > AMI Diagnostics** shows a warning.

### 2. Serve the ASL Web UI on HenWen's site only

```bash
sudo bash /opt/HenWen2/asl-web-ui/apply.sh     # safe to re-run
sudo bash /opt/HenWen2/asl-web-ui/rollback.sh  # undo the last run
```

The package serves `/asl-web-ui/` on every website on the server, except HenWen's own, where HenWen answers that address. The script fixes both: the UI is served at `https://<HenWen hostname>/asl-web-ui/` and on no other site. Run it again after installing the package, because the install turns the server-wide setting back on once. Manager shows a reminder while it is needed.

## What changed in Manager

HenWen no longer has its own pages for the jobs the ASL Web UI does. These were removed (PR #20):

| Removed from Manager | Do it in the ASL Web UI |
|---|---|
| General, Node and template settings | **Nodes** |
| Raw Editor | **Manual Config Edit** |
| rpt.conf Backups | **Manual Config Edit** keeps a change history; **Backups** makes whole-server archives |
| Asterisk Console | **Asterisk > Console**, and **Diagnostics** for the log |
| Installing Asterisk updates | **Diagnostics > Software updates**, which hands off to Cockpit |

What HenWen still does with `rpt.conf`: **macros and schedules stay editable** in Manager, and DVSwitch setup still writes its own node stanza. Manager still checks weekly for Asterisk updates and tells you when one is available; it no longer installs them.

A box without the ASL Web UI has no browser page for those settings: edit `/etc/asterisk/rpt.conf` by hand there, or install `asl-web-ui` (Debian 13).

When the ASL Web UI is installed and step 2 is done, owners and superusers get an **ASL Web UI** link in Manager's sidebar. The link appears only when Manager is opened through the node's web address, not on HenWen's own port.

## Two things to know

- **Renaming or removing a node.** The ASL Web UI renames a node in `rpt.conf`, but HenWen's connectors, node IDs, announcements, permanent links and lockouts keep the old number. Manager shows a warning listing them, with a **Re-point** button to move them to a node that still exists. A DVSwitch bridge node is listed too, and is changed on the DVSwitch page.
- **Saving from an old page.** If `rpt.conf` changed since a Manager page loaded it (in the ASL Web UI, another tab, or by hand), HenWen refuses a macro or schedule save and asks you to reload, so the newer edit isn't overwritten.

## HTTPS certificates

Let HenWen's `tx-spike/setup-https.sh` own the certificate for HenWen's hostname. Don't request that same hostname from the ASL Web UI's HTTPS page: two sites would claim it and Apache would serve whichever loads first.
