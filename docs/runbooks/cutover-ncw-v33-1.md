# Cutover checklist: first release ncw-v33-1

Moves the live instance from the official Nextcloud 33.0.9 archive to the first flavored release, `ncw-v33-1`
(`ncw-flavor1-v33.0.9.27.zip`). The Nextcloud version does not change; the apps, the configuration, the theme and
the build number do. The rules this checklist follows are in [05-deployment.md](../spec/05-deployment.md) and
[07-validation.md](../spec/07-validation.md).

How to use it: do the staging rehearsal first, record its result, then do the cutover. Tick a box only when its
check passed. Replace the `<...>` values with the ones of your deployment. Anything that fails stops the run at that
step: there is no rollback (see "If something fails").

## Roles

| Role | Does |
|---|---|
| Release owner | Decides go and no-go, keeps this checklist, records the results, updates the open items |
| Platform engineer | Owns the deployment (chart): configuration mounts, environment, the install and upgrade steps |
| Backup and database owner | Makes and confirms the backup, and restores it for the rehearsal (the backup systems are outside this design) |
| Nextcloud administrator | Runs the app and branding checks and the post-cutover checks |

## What is in the release

- Artifact: `ncw-flavor1-v33.0.9.27.zip`, build number 27 (the version becomes `33.0.9.1.27`), GitHub release
  `ncw-v33.0.9-1`, built from the snapshot `rc/ncw-v33-1` at commit `6a969a3`.
- Apps added (pinned release tags): contacts 8.10.0, calendar 6.6.6, tasks 0.18.1, groupfolders 21.0.16, notes 6.1.1.
  Groupfolders is enabled by `ncw-configure.sh` after the install, not by the installer.
- Apps removed: `workflowengine`, `firstrunwizard` and `support` (`support` has no public source, so it is not built).
- Instance changes the users will see: the enforced theme (the dummy logo and favicon, **placeholder** design
  values), user theming switched off, the system mail template, **placeholder** homepage, imprint and privacy links
  on `example.invalid`, the product name "IONOS Nextcloud Workspace". The app store and the web updater are off.
- The first release carries placeholder brand values and cannot change; real values mean a new release number.

## 0. Go or no-go (release owner, before anything else)

- [ ] **Brand values decided.** The placeholder links and the dummy logo are visible to users on a live instance.
  Decide: cut over with release 1 as it is, or wait for release 2 with the real values. Write the decision here:
  ______________
- [ ] **Backup window agreed** with the backup and database owner, and the maintenance window announced to users.
- [ ] **Production versions confirmed:** MariaDB 11.4.8 (the release was upgrade-tested on this image), PHP version
  recorded: ______ (the CI smoke tests run on the runner's PHP, not on yours).
- [ ] **Artifact checked** (platform engineer): `sha256sum -c ncw-flavor1-v33.0.9.27.zip.sha256` is OK; the
  attestation verifies (`gh attestation verify ncw-flavor1-v33.0.9.27.zip -R printminion-co/mk-nc-server`, needs a
  recent GitHub CLI); `version.json` inside the zip says kind `release`, release number 1, snapshot branch
  `rc/ncw-v33-1`, build number 27.

## 1. Preparation (platform engineer and Nextcloud administrator)

On the live instance, read-only:

- [ ] `occ status` shows version `33.0.9.1` (the base release, no build number yet). Record: ______________
- [ ] `occ app:list --output=json_pretty` saved. Every enabled app is either in the artifact (`ncw resolve` output, or
  `app-config.json` and `core/shipped.json` of the artifact) or on the removed list. The app store is blocked at the
  firewall, so no app was installed or updated from it and the live instance has the apps of the official archive
  only; an enabled app that is in neither place is a stop-and-decide item.
- [ ] `config.php` of the live instance has **no** `updater.release.channel` and **no** `apps_paths`. If either exists,
  remove it once, as the design requires (`updater.release.channel` overrides the channel in `version.php` and would
  turn the integrity check back on; the build generates the app roots in `config/00-apps-paths.config.php`).
- [ ] The deployment keeps the flavor's configuration files in place: the artifact's `config/` holds
  `00-apps-paths`, `01-themes`, `10-core`, `11-theme`, `12-mail`, `13-clients` and `50-flavor` partials. The
  deployment's own files (`instance.config.php` with the installed state, `server.config.php` with everything else)
  are mounted into `config/` as **individual files** so the partials stay.
- [ ] The deployment supplies the instance state (`instanceid`, `passwordsalt`, `secret`, `installed`) and
  survives the version change from `33.0.9.1` to `33.0.9.1.27` without a manual edit. The flavor declares no
  environment variables.
- [ ] The chart's upgrade step is ready (see steps 3.1 to 3.7) and runs `bash ncw-configure.sh` with the same
  environment as the instance (bash 4.4 or newer and the instance's `php`).
- [ ] The logs go where the team reads them (for example syslog).

## 2. Staging rehearsal (all roles)

A staging deployment that mirrors production (MariaDB 11.4.8, the object store), restored from a recent backup by
the backup and database owner.

- [ ] Restore date and time of the backup recorded: ______________
- [ ] Run steps 3.1 to 3.8 on staging, with the same chart and values as production.
- [ ] Run the post-cutover checks (step 4) on staging.
- [ ] Note the duration of each step: ______________
- [ ] Rehearsal result (pass or fail, what was found, what changed): ______________
- [ ] A failing rehearsal means: fix, restore again, repeat. Do not cut over until one rehearsal passes unchanged.

## 3. Cutover (one maintenance window)

| # | Step | Who | Check that confirms it |
|---|---|---|---|
| 3.1 | Backup finished and confirmed for the database, the object store and the instance config; note the time | Backup and database owner | Written confirmation with the backup id and time |
| 3.2 | Maintenance mode on: `occ maintenance:mode --on` | Platform engineer | `occ status` shows `maintenance: true` |
| 3.3 | Disable the apps of `removed-apps.json` on the old version: `occ app:disable <id>` for each. Skip an app the old version does not have. `workflowengine` is always enabled on 33 and refuses (exit status 2, "can't be disabled"): tolerate **exactly that refusal**, stop on any other failure | Platform engineer | No unexpected failure; `workflowengine` refusal noted |
| 3.4 | Swap in the artifact: the new code tree replaces the old one, keeping `config/config.php`, the deployment's partials and the data | Platform engineer | `version.json` in the running tree names build 27 and release 1 |
| 3.5 | `occ upgrade` | Platform engineer | Exits 0; the log has one `Disabled incompatible app: workflowengine` line and nothing else of that kind. **This is the point of no return** |
| 3.6 | `bash ncw-configure.sh` (imports `app-config.json`, sets the special settings, enables groupfolders) | Platform engineer | Exits 0; it prints one line per step, groupfolders enabled |
| 3.7 | Check the apps against the flavor: `occ app:list --output=json_pretty` | Nextcloud administrator | `workflowengine`, `firstrunwizard` and `support` are absent; `always` and `default` apps enabled; groupfolders enabled |
| 3.8 | Maintenance mode off: `occ maintenance:mode --off` | Platform engineer | `occ status` shows `maintenance: false` and version `33.0.9.1.27` |

## 4. Post-cutover checks (Nextcloud administrator)

Use a test account with an app password, not a personal one. `<url>` is the instance URL.

- [ ] `<url>/status.php`: `installed` true, `maintenance` false, `needsDbUpgrade` false, `version` `33.0.9.1.27`.
- [ ] The login page loads, shows the enforced theme and the dummy logo, and no personal theming choices are offered.
- [ ] Log in. The files page, the admin settings and the admin overview load without errors.
- [ ] OCS capabilities: `curl -u <user>:<app password> -H 'OCS-APIRequest: true' '<url>/ocs/v1.php/cloud/capabilities?format=json'` answers 200.
- [ ] WebDAV: list `<url>/remote.php/dav/files/<user>/` (PROPFIND), upload a small file (PUT), download it (GET), the
  content is identical, delete it.
- [ ] Contacts, Calendar, Tasks, Notes and Group folders open for the test account; a group folder can be created.
- [ ] A system mail (for example the admin settings "send test email"): it uses the IONOS template and shows no
  upstream marketing.
- [ ] The personal settings page links the source of the running version
  (`https://github.com/printminion-co/mk-nc-server/tree/ncw-v33.0.9-1`).
- [ ] Background jobs ran once (your cron mechanism); `occ files:scan <test user>` on the test account only (a scan of
  all users on a production object store can be heavy: scope it).
- [ ] The log since the cutover has no new error entries except the known ones below.

Known, expected log entries after the upgrade (not failures): `Disabled incompatible app: workflowengine` once;
the error `No application directories are marked as writable` (the app folders are read-only by design);
level-2 warnings from `cron.php` for the background jobs of the removed apps (`support`, `workflowengine`,
`firstrunwizard`), which stay registered.

## If something fails

There is no rollback: Nextcloud refuses to run a code version lower than the installed one, and the build number
must only go up. Backups are made by other systems.

- Before step 3.5 (the upgrade): swap the old code tree back, turn maintenance mode off, nothing was migrated.
  Record the failure and stop.
- From step 3.5 on: fix forward if the cause is small (a missing setting, a wrong mount). If the instance is
  damaged, the backup and database owner restores the database, the object store and the config from the backup of
  step 3.1, and the old code tree goes back with them. Decide this together with the release owner and write down who
  decided and when.
- Never deploy a build number lower than the installed one. A corrected release needs a new release number (the
  snapshot is never rewritten), for example `ncw-v33-2`.

## 5. Record and close (release owner)

- [ ] The rehearsal result and the cutover result (start, end, duration, anything unexpected) are written on the
  tracker issue of the first release.
- [ ] The open items of the design are updated or closed ([08-limits-and-open-items.md](../spec/08-limits-and-open-items.md)):
  tag naming confirmed, the names in public places, the licensing note, the brand values (placeholders replaced or
  a dated plan), the admin theming section that stays visible, the removed apps' background jobs.
- [ ] The decisions taken in step 0 are written down.
