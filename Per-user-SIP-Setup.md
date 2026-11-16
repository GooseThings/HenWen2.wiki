# Per-user SIP Setup

Each HenWen account with a callsign gets its own Asterisk SIP login. The owner sets this up once, then assigns a callsign per account.

## One-time (owner, root shell)

```bash
sudo bash /opt/HenWen2/setup/sip-users/apply.sh
sudo bash /opt/HenWen2/scripts/provision-sudoers.sh
```

`apply.sh` adds one `#tryinclude` to `pjsip.conf` and one to `extensions.conf`. They load the files HenWen generates in `/etc/asterisk/custom/`. You can also start it from the card on **Manager → TX Diagnostics**, once the sudoers line is in place. HTTPS and the browser TX setup must already be done: see [[Listen and Transmit]].

## Assigning a callsign

Go to **Manager → User Management** and set the **Callsign** field. HenWen then:

- creates a SIP endpoint `henwen-u-<callsign>`. Its dialplan reaches only that account's own node, so a leaked credential can't dial anywhere else.
- links the account to the node as `<CALLSIGN>`, for example `N8GMZ`;
- generates a random SIP secret. Only that account's own session ever receives it, and `/api/users` never returns it.
- reloads PJSIP and the dialplan, but only when a generated file actually changed.

The secret changes whenever the account's password changes or its callsign changes. Clearing the callsign or deleting the account removes the login and **hangs up any call it has open**.

The SIP files are also re-rendered each time HenWen starts, so an upgrade that changes their format takes effect without editing any account.

## Checking a login without a browser

```bash
sudo /opt/HenWen2/setup/sip-users/check-register.py --user henwen-u-n8gmz --auth-user N8GMZ --password '<secret>'
```

This should print `PASS`, and `pjsip show endpoints` should list `henwen-u-n8gmz`. The SIP user is the endpoint name, and the auth user is the callsign.
