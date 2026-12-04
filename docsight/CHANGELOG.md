# Changelog

## v2026-11-29.1-addon.1

#### Good to know after updating

Most installations need to do nothing. A few things behave differently:

- **Trusted Types are enforced.** Browsers that support them now block HTML that does not go through DOCSight's policy, instead of only reporting it in the console. ([itsDNNS/docsight#1252](https://github.com/itsDNNS/docsight/pull/1252), [itsDNNS/docsight#1137](https://github.com/itsDNNS/docsight/issues/1137))
- **Community modules** keep the previous report-only mode while one of them runs JavaScript or serves its own routes without declaring `"trustedTypes": true` in its manifest. The log names the module and Doctor shows a warning (`modules.trusted_types`). Module authors: DOCSight v2026-11-22.1 and older reject manifests with this field, so raise `minAppVersion` when you add it. See [Modules](https://github.com/itsDNNS/docsight/wiki/Modules). ([itsDNNS/docsight#1252](https://github.com/itsDNNS/docsight/pull/1252))
- **Community module updates show up right away.** After a module update the browser loads the module's new files instead of the copies the app cached for offline use. Module authors: raise the manifest `version` whenever your files change. ([itsDNNS/docsight#1253](https://github.com/itsDNNS/docsight/pull/1253))

#### Security

- The `docsight` Trusted Types policy loads before any script that writes HTML, so inline scripts of community modules can use it too. ([itsDNNS/docsight#1252](https://github.com/itsDNNS/docsight/pull/1252))
- `SECURITY.md` lists the Content-Security-Policy DOCSight actually sends. ([itsDNNS/docsight#1252](https://github.com/itsDNNS/docsight/pull/1252))

#### Fixes

- A community module whose manifest has an invalid `type` no longer stops module discovery; it is skipped like any other invalid module. ([itsDNNS/docsight#1252](https://github.com/itsDNNS/docsight/pull/1252))
- The check for community modules with inline JavaScript covers every template file a module can render, not only `.html` files. ([itsDNNS/docsight#1252](https://github.com/itsDNNS/docsight/pull/1252))
- Doctor skips community modules that DOCSight does not load (invalid manifests, duplicate IDs, IDs of built-in modules), so it no longer warns about them. ([itsDNNS/docsight#1252](https://github.com/itsDNNS/docsight/pull/1252))
- The offline app caches module files whose version contains a quote under the right address. ([itsDNNS/docsight#1253](https://github.com/itsDNNS/docsight/pull/1253))

#### Dependencies

- certifi 2026.11.20, pypdf 7.1.1 and soupsieve 4.1.3; pyyaml 6.0.4 for the test suite. ([itsDNNS/docsight#1169](https://github.com/itsDNNS/docsight/pull/1169), [itsDNNS/docsight#1250](https://github.com/itsDNNS/docsight/pull/1250))
- CI uses astral-sh/setup-uv 10.4.0. ([itsDNNS/docsight#1251](https://github.com/itsDNNS/docsight/pull/1251))

#### Container images

- `ghcr.io/itsdnns/docsight:v2026-11-29.1`
- `ghcr.io/itsdnns/docsight:stable`
- `ghcr.io/itsdnns/docsight:latest`

Use `stable` to follow releases only; `latest` also follows changes on `main`.

#### Support the project

If DOCSight helps you understand and document your connection, you can support its continued development through [Ko-fi](https://ko-fi.com/itsdnns), [GitHub Sponsors](https://github.com/sponsors/itsDNNS) or [PayPal](https://paypal.me/itsDNNS).

**Full diff:** https://github.com/itsDNNS/docsight/compare/v2026-11-22.1...v2026-11-29.1

[Upstream release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-29.1)

## v2026-11-18.1-addon.1

#### Important: API tokens are limited to what integrations need

API tokens for Home Assistant, scripts and other integrations could do almost everything an admin can do, including downloading backups and restoring them. From this release on, a token can read data and make only the changes integrations need (security advisory [GHSA-45wf-5j92-r47x](https://github.com/itsDNNS/docsight/security/advisories/GHSA-45wf-5j92-r47x)).

**What you need to do after updating:**

- **Sign in again once.** DOCSight renews its session key during the update, so every browser is signed out one time.
- **Integrations that only read data, trigger a poll or a speedtest, acknowledge events, or write journal entries and incidents** keep working as before.
- **Scripts that use a token to delete entries, import files, upload attachments, change settings, run or restore backups, or manage modules and themes** now get `403 Session authentication required`. Do these in the browser. If your integration needs one of them, please open an issue.
- **After restoring a backup on a new installation,** create new API tokens for your integrations. A restore keeps the tokens of the running installation, so a token you revoked cannot come back with an old backup.

See the [API Reference](https://github.com/itsDNNS/docsight/wiki/API-Reference#authentication) for the full list of what a token can change.

#### Special thanks

- [@orshih6](https://github.com/orshih6) for responsibly reporting that an API token could reach backups and act as admin ([GHSA-45wf-5j92-r47x](https://github.com/itsDNNS/docsight/security/advisories/GHSA-45wf-5j92-r47x)).

#### Security fixes

- API tokens work on `/api/` routes only and can change data only where integrations need it; every other change needs a browser sign-in and is written to the audit log. ([itsDNNS/docsight#1145](https://github.com/itsDNNS/docsight/pull/1145))
- Backups no longer contain the session signing key, and DOCSight renews the key once on update. ([itsDNNS/docsight#1145](https://github.com/itsDNNS/docsight/pull/1145))
- Restoring a backup keeps the current API tokens and loads the restored encryption key right away instead of after a restart. ([itsDNNS/docsight#1145](https://github.com/itsDNNS/docsight/pull/1145))
- Incident reports no longer load files or web addresses referenced inside an attachment. ([itsDNNS/docsight#1145](https://github.com/itsDNNS/docsight/pull/1145))
- Restore errors no longer show internal error details. ([itsDNNS/docsight#1139](https://github.com/itsDNNS/docsight/pull/1139))

#### Container images

- `ghcr.io/itsdnns/docsight:v2026-11-18.1`
- `ghcr.io/itsdnns/docsight:stable`
- `ghcr.io/itsdnns/docsight:latest`

Use `stable` to follow releases only; `latest` also follows changes on `main`.

#### Support the project

If DOCSight helps you understand and document your connection, you can support its continued development through [Ko-fi](https://ko-fi.com/itsdnns), [GitHub Sponsors](https://github.com/sponsors/itsDNNS) or [PayPal](https://paypal.me/itsDNNS).

**Full diff:** https://github.com/itsDNNS/docsight/compare/v2026-11-15.2...v2026-11-18.1

[Upstream release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-18.1)

## v2026-11-15.2-addon.1

#### Important: DOCSight now always asks for an admin password

Until now, a DOCSight installation without an admin password was open to everyone on the network, including its settings, stored modem passwords and backups. From this release on, DOCSight stays locked until an admin password is set (security advisory [GHSA-g3mq-xq73-rwr6](https://github.com/itsDNNS/docsight/security/advisories/GHSA-g3mq-xq73-rwr6)).

**What you need to do after updating:**

- **You already use an admin password:** nothing changes.
- **You have no admin password:** open DOCSight in your browser within 15 minutes after the update. DOCSight shows "Set an admin password". Choose a password with at least 8 characters, and you are signed in again. Your settings and history stay as they are.
- **You opened DOCSight later and it asks you to restart:** for your protection, the first password can only be set within 15 minutes after DOCSight starts. Restart the DOCSight container (for example `docker restart docsight`, or the restart button in Portainer, Unraid or Synology) and open DOCSight again.
- **You deliberately run DOCSight without a password**, for example behind your own login proxy: set `AUTH_DISABLED=true`. DOCSight then stays open as before and shows a warning in the log, in Settings and in Doctor.

Clearing the admin password in Settings no longer turns sign-in off; it is only possible when `AUTH_DISABLED=true` is set or in the Windows desktop app.

The Windows desktop app and the demo mode need no password, because the desktop app only listens on your own computer.

Restoring a backup now always requires signing in, also during the first setup. On a new installation you set the admin password first and can then restore your backup in the setup as before; afterwards, sign in with the admin password stored in the backup. If the backup comes from an installation without a password, DOCSight asks you to set one again.

#### Special thanks

- [@shravank75](https://github.com/shravank75) for responsibly reporting that installations without an admin password were open to everyone on the network ([GHSA-g3mq-xq73-rwr6](https://github.com/itsDNNS/docsight/security/advisories/GHSA-g3mq-xq73-rwr6)).

#### Security fixes

- DOCSight requires an admin password before it can be used. The first password is set in the browser within 15 minutes after start; `AUTH_DISABLED=true` keeps an installation open on purpose and is flagged in the log, in Settings and in Doctor. ([itsDNNS/docsight#1138](https://github.com/itsDNNS/docsight/pull/1138))
- Restoring a backup always requires a signed-in admin, also before the modem is configured. ([itsDNNS/docsight#1138](https://github.com/itsDNNS/docsight/pull/1138))
- Passwords that start like a stored hash (for example `scrypt:...`) are hashed instead of being saved as they are. ([itsDNNS/docsight#1138](https://github.com/itsDNNS/docsight/pull/1138))
- New Doctor check `auth.admin_password` shows whether the installation is protected. ([itsDNNS/docsight#1138](https://github.com/itsDNNS/docsight/pull/1138))

#### Container images

- `ghcr.io/itsdnns/docsight:v2026-11-15.2`
- `ghcr.io/itsdnns/docsight:stable`
- `ghcr.io/itsdnns/docsight:latest`

Use `stable` to follow releases only; `latest` also follows changes on `main`.

#### Support the project

If DOCSight helps you understand and document your connection, you can support its continued development through [Ko-fi](https://ko-fi.com/itsdnns), [GitHub Sponsors](https://github.com/sponsors/itsDNNS) or [PayPal](https://paypal.me/itsDNNS).

**Full diff:** https://github.com/itsDNNS/docsight/compare/v2026-11-15.1...v2026-11-15.2

[Upstream release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-15.2)

## v2026-11-02.1-addon.2

> **Added modem types to the `modem_type` option (new upstream drivers, added automatically):** pyur_fast3896, sb8200_cbn

_Re-release of the add-on with the upstream release notes (no upstream change)._

#### Highlights

- **Security updates for PDF handling and image processing.** pypdf 6.21.4 fixes several denial-of-service issues with crafted PDF files, which matters for imported BNetzA measurement reports. Pillow moves to 13.0.0 and certifi to 2026.10.23. ([itsDNNS/docsight#1093](https://github.com/itsDNNS/docsight/pull/1093), [itsDNNS/docsight#1100](https://github.com/itsDNNS/docsight/pull/1100))
- **The setup wizard asks for the poll interval in seconds.** It used to say minutes while DOCSight always used seconds, so entering 60 for an hour polled every minute, and a small value blocked the final step without a visible message. Out-of-range values are now flagged right where they are typed. ([itsDNNS/docsight#1084](https://github.com/itsDNNS/docsight/pull/1084))
- **Corrected translations of DOCSIS terms.** Polling was translated as voting or opinion surveys, and upstream, downstream, US/DS and power in non-technical senses such as rivers, the United States or political power. More than 1,700 strings across 22 languages now use the technical terms. ([itsDNNS/docsight#1085](https://github.com/itsDNNS/docsight/pull/1085), [itsDNNS/docsight#1088](https://github.com/itsDNNS/docsight/pull/1088))

#### Special thanks

- [@septatrix](https://github.com/septatrix) for reporting and analysing the wrong poll interval unit in the setup wizard ([itsDNNS/docsight#1083](https://github.com/itsDNNS/docsight/issues/1083)).

#### Maintenance

- CI fails when a dependency lock drifts from its inputs, so the Windows locks can no longer fall behind `requirements.txt`. ([itsDNNS/docsight#1082](https://github.com/itsDNNS/docsight/pull/1082))
- Tests that create symlinks skip only where Windows denies the privilege, and the compact axis label test no longer depends on the machine locale. ([itsDNNS/docsight#1086](https://github.com/itsDNNS/docsight/pull/1086), [itsDNNS/docsight#1087](https://github.com/itsDNNS/docsight/pull/1087))
- Browser tests run on Ubuntu 26.04 with Playwright 1.64.1. ([itsDNNS/docsight#1100](https://github.com/itsDNNS/docsight/pull/1100))
- Updated py-vapid to 1.9.6 and soupsieve to 3.0.4, plus GitHub Actions updates. Dependabot now groups minor and patch updates per ecosystem. ([itsDNNS/docsight#1092](https://github.com/itsDNNS/docsight/pull/1092), [itsDNNS/docsight#1079](https://github.com/itsDNNS/docsight/pull/1079), [itsDNNS/docsight#1098](https://github.com/itsDNNS/docsight/pull/1098), [itsDNNS/docsight#1099](https://github.com/itsDNNS/docsight/pull/1099), [itsDNNS/docsight#1077](https://github.com/itsDNNS/docsight/pull/1077), [itsDNNS/docsight#1080](https://github.com/itsDNNS/docsight/pull/1080), [itsDNNS/docsight#1081](https://github.com/itsDNNS/docsight/pull/1081), [itsDNNS/docsight#1089](https://github.com/itsDNNS/docsight/pull/1089))

#### Container images

- `ghcr.io/itsdnns/docsight:v2026-11-02.1`
- `ghcr.io/itsdnns/docsight:stable`
- `ghcr.io/itsdnns/docsight:latest`

Use `stable` to follow releases only; `latest` also follows changes on `main`.

#### Support the project

If DOCSight helps you understand and document your connection, you can support its continued development through [Ko-fi](https://ko-fi.com/itsdnns), [GitHub Sponsors](https://github.com/sponsors/itsDNNS) or [PayPal](https://paypal.me/itsDNNS).

**Full diff:** https://github.com/itsDNNS/docsight/compare/v2026-10-14.1...v2026-11-02.1

[Upstream release notes](https://github.com/itsDNNS/docsight/releases/tag/v2026-11-02.1)

## v2026-11-02.1-addon.1

- Update to upstream `v2026-11-02.1` (automated release).

## v2026-10-14.1-addon.1

- Update to upstream `v2026-10-14.1` (automated release).

## v2026-10-08.1-addon.1

- Update to upstream `v2026-10-08.1` (automated release).

## v2026-09-16.1-addon.1

- Update to upstream `v2026-09-16.1` (automated release).

## v2026-09-06.1-addon.1

- Update to upstream `v2026-09-06.1` (automated release).

## v2026-08-30.1-addon.1

- Update to upstream `v2026-08-30.1` (automated release).

## v2026-08-21.1-addon.1

- Update to upstream `v2026-08-21.1` (automated release).

## v2026-08-13.1-addon.1

- Update to upstream DOCSight `v2026-08-13.1`, which adds URL path-prefix
  support (itsDNNS/docsight#783) plus module static-path hardening
  (#784) and report-period fixes.
- Home Assistant sidebar support via Ingress: new `web_ui` option,
  `ingress` (default) serves the UI through the sidebar, `direct` keeps
  the previous port-8765 behavior. The modes are mutually exclusive --
  DOCSight renders URLs for exactly one mount point.

  **If you access DOCSight directly on port 8765** (bookmark, your own
  reverse proxy), set `web_ui` to `direct` after updating.

## v2026-08-07.1-addon.7

- Zero-config MQTT: with the default broker host and no credentials set,
  connection details are now fetched automatically from the Mosquitto
  add-on via the Supervisor's MQTT service. Manually configured values
  still win, and a blank `mqtt_host` still disables MQTT.
- Home Assistant backups now stop the add-on briefly (`backup: cold`) so
  the SQLite history database is captured in a consistent state.
- Hardened the startup script (strict shell mode, safer option parsing).

## v2026-08-07.1-addon.6

- Housekeeping release, no functional changes to DOCSight itself:
  `run.sh` now chowns `/data/backups` by user name (`appuser`) instead of
  hardcoded UID 1000, stale comment in `config.yaml` about manually setting
  the backup path removed (the symlink handles it since addon.5), MQTT
  disable edge case documented in DOCS.md, CI now also tags images as
  `latest`.

## v2026-08-07.1-addon.5

- Symlink `/backup` to `/data/backups` in the Dockerfile, so DOCSight's
  scheduled/automatic backup feature (which isn't env-configurable and
  defaults to writing to `/backup`) persists in the add-on's own `/data`
  volume without needing anything changed in DOCSight's `/settings`. The
  manual "download backup" button is unaffected -- it streams straight to
  the browser and never touches `/backup`.
- Smoke test now exercises this end-to-end: triggers a scheduled backup via
  the API and checks the file actually lands on the mounted `/data` volume.
  (It caught a real bug during development: `os.makedirs("/backup", ...)`
  fails on a dangling symlink on the very first run, before `/data/backups`
  exists yet. Fixed by having `run.sh` create and `chown` it upfront.)

## v2026-08-07.1-addon.4

- Revert the `/backup` mapping added in addon.3. Checked Supervisor's
  source: `map: - type: backup` bind-mounts the single, shared Home
  Assistant system-backup folder used for real `.tar` snapshots, not an
  isolated per-add-on location -- not the right place for an unrelated
  app's own export files. `/data` is the actually-intended mechanism
  (Supervisor already includes it automatically in every HA backup); see
  DOCS.md for pointing DOCSight's own backup path at `/data/backups`.

## v2026-08-07.1-addon.3

- Map DOCSight's built-in backup/export path (`/backup`) to Home
  Assistant's real backup folder, so exports created through DOCSight's
  own UI actually persist instead of being lost on the next image update.
- Add `watchdog` pointed at DOCSight's `/health` endpoint, so Supervisor
  restarts the add-on if it crashes or hangs.
- Add `webui` so the add-on's info page has a direct "Open Web UI" button.

## v2026-08-07.1-addon.2

- Fix container failing to start with only gosu's usage help printed to
  the log. Declaring a new `ENTRYPOINT` in the Dockerfile silently reset
  the `CMD` inherited from the upstream image to empty, so `run.sh` had
  nothing to hand off to `/entrypoint.sh`. `CMD` is now re-declared
  explicitly in the Dockerfile.

## v2026-08-07.1-addon.1

- Initial release. Wraps upstream DOCSight `v2026-08-07.1`.
