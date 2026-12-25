# casaos-appstore — HANDOVER

Last updated: 2026-12-25

## What this is

A single-app CasaOS store (`vu2cpl-immich`) that republishes the official
Immich compose soon after each release, so CasaOS's native **Update** button
keeps the shack's Immich current. Consumer: `macmini-server`
(192.168.1.213), whose installed app `immich`
(`/var/lib/casaos/apps/immich/docker-compose.yml`) carries
`store_app_id: vu2cpl-immich`. Public repo (Manoj's explicit choice,
2026-09-17), since CasaOS can't download from a private one.

## Why it exists (2026-09-17 findings)

- Official CasaOS store Immich = v2.7.2, never moved to v3 (v3.0.0 came
  out 2026-07-02). Big Bear = v3.1.0, last bumped 2026-08-02. The shack runs
  3.2.2, so neither store could run its database (Immich won't downgrade).
- CasaOS itself is effectively unmaintained (last release v0.4.15,
  2024-12-19; AppManagement last commit 2025-04-16). The box runs
  casaos-app-management v0.4.5.
- CasaOS source facts this design relies on (CasaOS-AppManagement
  `service/appstore_management.go`, `service/compose_app.go`,
  `service/appstore.go`):
  - update available = main service image **tag** differs from the store
    copy's (digest comparison only for `:latest`); cached 1 h, purged on a
    store refresh;
  - `Update()` requires identical service names in both directions, then
    replaces **only `image:`** per service, marshals the compose back
    and pulls/applies. Volumes, env and paths are preserved;
  - store refresh every 10 min, **skipped unless HEAD Content-Length
    changed** → GitHub branch archives (no Content-Length) never refresh
    after the first download; release assets work;
  - store app ID = compose `name:`; duplicate IDs across stores resolve
    in random map order, hence `vu2cpl-immich` rather than `immich`.

## Current state

- **2026-12-25: Immich v3.4.3 → v4.0.1 and Postgres 14 → 19, done by hand
  on macmini-server, then v4.0.1 approved in the store.** v4.0.0/v4.0.1 were
  held (#4, #5) for the major version and two compose changes (ML lost
  `MACHINE_LEARNING_MODEL_REVISION: v2`, now the default; server gained a
  `/cache` mount). **The hold diff did not show the third change:** upstream
  moved the database image to `postgres:19-vectorchord1.5.0`. The Update button
  would have put Postgres 19 on the Postgres 14 data folder. So, on the server:
  1. Backups in `/home/manoj/immich-app/backup-pre-v4-20261225/`:
     `immich-dump.sql.gz` (pg_dump, 585 MB), `pgdata-pg14-cold.tar.gz` (cold
     tar of the stopped data folder, 1.1 GB), `docker-compose.yml.pre-v4`.
  2. Pre-pulled the images, stopped the stack, edited
     `/var/lib/casaos/apps/immich/docker-compose.yml`: server + ML `v4.0.1`,
     `IMMICH_VERSION: v4`, model-revision line removed, new valkey digest,
     cache bind `/home/manoj/immich-app/cache:/cache`, database
     `postgres:19-vectorchord1.5.0-upgrade`.
  3. Started the database alone: `Major upgrade 14 -> 19 complete` in about
     a minute; data now in `postgres/19`, old cluster kept as `postgres/14.bak`.
  4. Started the rest: v4 migrations ran, VectorChord 1.5.0 created,
     `clip_index` (84,881 rows) and `face_index` (115,437) rebuilt in seconds,
     `No schema drift detected`. 86,660 assets, all 4 containers healthy,
     API reports 4.0.1.
  5. Switched the database to plain `postgres:19-vectorchord1.5.0` (same
     data folder; healthy, same asset count).
  6. Ran the workflow with `approve=v4.0.1` (published `immich-v4.0.1`, closed
     #4 and #5). The store's four images now equal the installed ones, so no
     Update is pending.
  Rollback while `14.bak` exists: stop the stack, delete `postgres/19`, move
  the contents of `postgres/14.bak` back into `postgres/`, restore
  `docker-compose.yml.pre-v4`. **Not yet checked by Manoj in the browser or
  the phone apps** (v2 phone apps don't work with a v4 server).
- **2026-12-03: first held release worked through, v3.3.6 → v3.4.2.**
  v3.4.0, v3.4.1 and v3.4.2 were all held (issues #1–#3) for the same
  compose change: Immich's compose added
  `MACHINE_LEARNING_MODEL_REVISION: v2` to the ML service (opt-in to
  the newer, optimised model exports; default `main` keeps the old ones,
  immich-app/immich#31750). Added that line by hand to the live compose
  on macmini-server (backup `docker-compose.yml.bak-pre-3.4.2-20261203`
  beside it), ran the workflow with `approve=v3.4.2` (published
  `immich-v3.4.2`, closed all three issues), restarted
  `casaos-app-management`, then `PATCH /v2/app_management/compose/immich`.
  Result: 4/4 healthy, API reports 3.4.2, DB migrations ran clean, ML
  container has the variable, mounts unchanged, no update pending.
  Approving only the newest held tag is enough; publishing closes the
  older hold issues too.
- Releases 3.2.4 → 3.3.6 (2026-09 → 2026-11) published automatically and
  were installed with the Update button.
- First store release `immich-v3.2.2` published by the workflow on
  2026-09-17 (zip 1532 bytes; release-asset HEAD returns that
  Content-Length through GitHub's redirects).
- Registered in CasaOS on macmini-server 2026-09-17 (store id 2;
  catalog parsed `vu2cpl-immich` with the 3.2.2 images). Installed
  `immich` app linked via `store_app_id`; CasaOS then reported update
  available (`v3` → `v3.2.2`), and `PATCH
  /v2/app_management/compose/immich` (what the Update button calls)
  swapped exactly the image lines, kept volumes/env/ports, came back 4/4
  healthy with all assets and albums, and flipped to no update pending.
- Local test harness verified before publishing: bootstrap publish,
  noop rerun, `--force` → `-r2` with a changed zip size, hold from a
  simulated v3.0.0 baseline (v3.1.0's Breaking Changes section),
  `--approve`, and a hold with diff on a non-image compose change.
- Workflow `update-immich.yml`: every 6 h (`17 */6 * * *`) + manual
  dispatch (`approve`, `force` inputs).
- Store URL:
  `https://github.com/vu2cpl/casaos-appstore/releases/latest/download/casaos-appstore.zip`
- Telegram secrets **not set** (notices skipped); GitHub issues are the
  hold channel.

## Operating it

- **Held release** → issue titled `Immich vX.Y.Z hold: needs review`.
  Read it, do any listed manual edits on the server's compose file, then
  Run workflow with `approve=vX.Y.Z`. Publishing closes open review
  issues.
- **Changing `templates/immich/x-casaos.yml` or the script** changes the
  template hash, so the next run republishes the same Immich version as
  `immich-vX.Y.Z-r2`, `-r3`, …
- **Manual CasaOS store refresh** isn't needed; the 10-minute poll picks up
  a new release. Restarting `casaos-app-management` forces it.

## Open items

- [ ] After Manoj has checked Immich v4 (web, phones, smart search): delete
      `/home/manoj/immich-app/postgres/14.bak` and, later,
      `/home/manoj/immich-app/backup-pre-v4-20261225/` (about 3.5 GB together).
- [ ] `update_immich.py`: name a database image change (above all a Postgres
      major version) in the hold issue. Today the diff drops every `image:`
      line, so v4's Postgres 14 → 19 switch was invisible in #4/#5.
- [ ] Optionally set `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` repo
      secrets for publish/hold notices (Manoj to set; shack bot creds).
- [x] ~~First real upstream release after 3.2.2: confirm the tile shows
      Update and that clicking it lands cleanly.~~ Done: 3.2.4 → 3.3.6
      came through the Update button, and the held 3.4.2 landed cleanly
      on 2026-12-03 (4/4 healthy, version bump).
