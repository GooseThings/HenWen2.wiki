# Status

The full plan and the reasons behind each decision are in [`docs/HENWEN2-PLAYBOOK.md`](https://github.com/GooseThings/HenWen2/blob/main/docs/HENWEN2-PLAYBOOK.md).

| Phase | What | State |
|---|---|---|
| 0 | Fork, service, database | Done |
| 1 | Measure the call audio: no self-echo; the on-air mix includes telemetry | Done |
| 2 | Per-user SIP accounts | Done, verified live 2026-11-10 |
| 3 | One call for Listen + PTT | Done: three users at once, 2026-11-10 |
| — | Listeners visible by callsign (PR #8) | Done 2026-11-11 |
| — | Listener keyed light; admins can disconnect listeners (PR #10) | Done 2026-11-11 |
| — | Coexist with the ASL Web UI: own AMI user, Apache scoping, stale-save guard, node re-point, read-only handover (PRs #12-#19) | Done 2026-11-11 |
| — | Manager pages the ASL Web UI replaces are removed (PR #20) | Done 2026-11-11 |
| — | Production runs next to the ASL Web UI: own AMI user, UI scoped to HenWen's site, Cockpit on the site's certificate | Done 2026-11-11 |
| — | First pre-release, [v2.0.0-beta.1](https://github.com/GooseThings/HenWen2/releases/tag/v2.0.0-beta.1) (PR #28) | Published 2026-11-16 |
| — | Launch Updater updates 2.0; Rotate SECRET_KEY and Change Ports act on `HenWen2` (PR #29) | Done 2026-11-16 |
| — | Repository organized into `henwen/`, `scripts/`, `setup/`, `systemd/`, `docs/` (PR #30) | Done 2026-11-16 |
| — | Second pre-release, [v2.0.0-beta.2](https://github.com/GooseThings/HenWen2/releases/tag/v2.0.0-beta.2) (PRs #29-#33) | Published 2026-11-16 |
| — | Walk through every ASL Web UI page on a HenWen box and record what breaks | Owed |
| — | Listen-only enforced in the call (`Rpt(...,Pm)`), and owner-enabled guest listening (PR #62, issue #60) | Done 2026-12-11 |
| — | Recognize listeners by their live call, not their name | Next |
| 4 | Recording and stream relay from the on-air mix | Planned |
| 5 | Remove the 1.x audio pipeline (listen-only enforcement landed early, PR #62) | Planned |
| 6 | Load testing, session cap, TURN, 1.x → 2.0 migration | Planned (the fresh-install installer is done) |
