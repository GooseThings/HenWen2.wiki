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

## What changes in Manager

When the ASL Web UI is installed:

- Owners and superusers get an **ASL Web UI** link in the sidebar.
- Pages it also covers carry a note saying where the same job lives there.

Once step 2 is done and the UI is running, and you open Manager through the node's web address:

- **General, Node and template settings, Raw Editor and Backups become read-only**, with a link to the ASL Web UI. Make those changes there.
- **Macros and schedules stay editable** in HenWen.
- To keep editing in HenWen anyway, add `Environment="ASL_WEB_UI_HANDOVER=0"` to the service file and restart.

Opening Manager directly on HenWen's own port never goes read-only, since the ASL Web UI isn't reachable from there.

## Two things to know

- **Renaming or removing a node.** The ASL Web UI renames a node in `rpt.conf`, but HenWen's connectors, node IDs, announcements, permanent links and lockouts keep the old number. Manager shows a warning listing them, with a **Re-point** button to move them to a node that still exists. A DVSwitch bridge node is listed too, and is changed on the DVSwitch page.
- **Saving from an old page.** If `rpt.conf` changed since a Manager page loaded it (in the ASL Web UI, another tab, or by hand), HenWen refuses the save and asks you to reload, so the newer edit isn't overwritten.

## HTTPS certificates

Let HenWen's `tx-spike/setup-https.sh` own the certificate for HenWen's hostname. Don't request that same hostname from the ASL Web UI's HTTPS page: two sites would claim it and Apache would serve whichever loads first.
