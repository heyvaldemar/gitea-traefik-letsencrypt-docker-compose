# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`gitea/gitea:28.5.0` moved to `gitea/gitea:29.0.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.31] - 2026-12-19

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:3b20550d48c2…` to `sha256:dc4093953f10…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.30] - 2026-12-18

### Changed

- **`gitea/gitea:28.4.0` moved to `gitea/gitea:28.5.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.29] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:91b9edc40277…` to `sha256:3b20550d48c2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.28] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.27] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.26] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [2.0.25] - 2026-11-25

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:10f9e886f772…` to `sha256:91b9edc40277…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.24] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.23] - 2026-11-20

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:5a407822929c…` to `sha256:10f9e886f772…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.22] - 2026-11-18

### Changed

- **`gitea/gitea:28.3.0` moved to `gitea/gitea:28.4.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.21] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.20] - 2026-11-14

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:1aac5b49cefd…` to `sha256:5a407822929c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.19] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.0.18] - 2026-11-07

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:1149d80408a6…` to `sha256:1aac5b49cefd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.17] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:92627e6a99f7…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.16] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:92627e6a99f7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.15] - 2026-11-06

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:40e8c839f86c…` to `sha256:1149d80408a6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.14] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.13] - 2026-11-01

### Changed

- **`gitea/gitea:28.2.0` moved to `gitea/gitea:28.3.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:64b99032e218…` to `sha256:40e8c839f86c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.12] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.11] - 2026-10-28

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:baa22e6286bf…` to `sha256:64b99032e218…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.10] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.9] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.8] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:c99dd5066e98…` to `sha256:baa22e6286bf…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.7] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:c961aa287d86…` to `sha256:c99dd5066e98…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.6] - 2026-10-19

### Changed

- **`gitea/gitea:28.1.0` moved to `gitea/gitea:28.2.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.5] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [2.0.4] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.3] - 2026-10-08

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:7e2070cf6ad0…` to `sha256:c961aa287d86…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.2] - 2026-10-07

### Changed

- **`gitea/gitea:28.0.0` moved to `gitea/gitea:28.1.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.1] - 2026-10-06

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:724292da1f2e…` to `sha256:7e2070cf6ad0…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [2.0.0] - 2026-10-01

### Changed

- **Gitea 28.** The release after 1.27.3, numbered 28.0.0. Two of its changes
  alter behaviour on an existing forge, and this template takes one of them
  out of your hands.

  **Actions run history is kept.** Gitea 28 adds `RUN_RETENTION_DAYS` and
  defaults it to 400: completed Actions runs older than that are deleted at
  the next midnight cron ([go-gitea/gitea#38855](https://github.com/go-gitea/gitea/pull/38855)).
  1.27 kept them for ever. The compose file sets it to `0`, which keeps
  everything, so pulling this release deletes nothing. Set
  `GITEA_ACTIONS_RUN_RETENTION_DAYS=400` in `.env` to take upstream's default,
  which matches how long GitHub keeps run history. The deploy job reads the
  value the running instance loaded and fails if it is not `0`.

  **Outbound git goes through an internal proxy** ([go-gitea/gitea#39426](https://github.com/go-gitea/gitea/pull/39426)).
  Migrations, mirrors and LFS fetches from other hosts now pass through it.
  In the default `lax` mode, `[security] ALLOWED_HOST_LIST` no longer
  restricts public hosts; `ALLOWED_DOMAINS`, `BLOCKED_DOMAINS` and
  `ALLOW_LOCALNETWORKS` under `[migrations]` are deprecated; `*` and IP
  wildcards are no longer accepted in those lists, and an invalid blocked
  entry stops the start. This template sets none of them, so nothing changes
  here. If you added any through `GITEA__...` variables, read that pull
  request before upgrading.

  **The schema migrates on first start, and the way back is a restore.** That
  is why this is a major here. The `backups` service takes the database and
  the data volume; confirm a recent one exists before pulling this on a live
  forge. `./update.sh` does not cross a major version unattended.

  CI starts v1.9.0 (Gitea 1.27.3) first on the same volumes, then this
  release on top of them, and runs the backup and restore tests against the
  upgraded instance.

- **`gitea/gitea:1.27.3` moved to `gitea/gitea:28.0.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **`GITEA_ACTIONS_RUN_RETENTION_DAYS`**, default `0`. How long Gitea keeps
  completed Actions runs; see the entry above.

## [1.9.0] - 2026-09-26

### Added

- **Traefik's timeouts on the HTTPS entry point can be set from `.env`.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT`
  default to Traefik's own values (60s, 0s, 180s), so nothing changes unless
  you set them. Traefik reads its static configuration from one source, here
  the command in the compose file, and an override file can only replace that
  command whole; a variable is the way to tune it and keep taking updates.
  The same change was asked for in the [Keycloak template](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose), and every template in the fleet gets it at once.

## [1.8.6] - 2026-09-25

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:dfbbb0ad8cab…` to `sha256:724292da1f2e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.5] - 2026-09-23

### Fixed

- **The application data restore merged instead of restoring.** It cleared
  `/bitnami/gitea/`, a path this stack does not have, then unpacked the archive
  over the live `/data`, so files created after the backup survived it. The
  database restore carried the database name, user and backup directory as
  literals, wrong for any `.env` that sets them differently.
  Both scripts now take every path, name and credential from the running
  backups container, accept the backup file name as an argument, stop the
  application while they work and start it again whatever happens, and CI
  runs them: a marker written after a backup must be gone once that backup
  is restored, for the database and for the application data. The tests
  used to restore with their own copy of the commands, which is how the
  shipped scripts could drift while every run was green.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.8.4] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.3] - 2026-09-19

### Security

- **`postgres:15` was rebuilt upstream**; the pin moved from `sha256:9b1d34adbce1…` to `sha256:dfbbb0ad8cab…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.2] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.8.1] - 2026-09-10

### Fixed

- **The archive is read back before it is called a backup.** The library
  tarball was renamed into place on tar's exit code alone. That code has never
  been a statement about whether the file it produced opens, and the gap is not
  theoretical: an archive truncated after tar had already exited still carries
  exit status 0, and the old condition promoted it, logged `Data backup OK`, and
  pruned older archives around it. Measured on a bench in the image this sidecar
  actually runs — a good archive passes, a blocked destination is refused by
  either condition, and a truncated one is caught only by the read-back.

  One `tar -tzf` between the write and the rename now decides it. The database
  dump is untouched: it is written as `pg_dump | gzip` under `set -o pipefail`,
  where a failure at either end of the pipe already fails the pipeline and
  nothing is renamed.

  Found by a new rule in [fleet-ops](https://github.com/heyvaldemar/fleet-ops)
  that asserts this property across every repository, written after one loop
  turned out to be missing it. Eighteen were.

## [1.8.0] - 2026-09-07

### Added

- **`update.sh`: move between release tags on purpose.** It updates to the latest release (a combination this repository's CI has booted and smoke-tested), refuses to cross a major version unattended, refuses to run over local changes, and names any new required variable before anything has moved. `--dry-run` says what would happen.

  finished backup would have, and it is the newest one, which is exactly what
  the restore script and the end-to-end test pick. Every backup is now written
  to `<name>.partial` and renamed only after the dump succeeds, so the real
  name never exists unless the file behind it is complete. Verified by killing
  a dump in flight: before, the restore path selected a file that failed
  `gzip -t`; after, it finds nothing to select.

## [1.6.0] - 2026-09-04

### Added

- **A shutdown grace period for PostgreSQL.** Docker stops a container with
  SIGTERM and ten seconds, then SIGKILL. That default is not always enough:
  PostgreSQL has a checkpoint to write, MariaDB has InnoDB to flush, and Redis
  saves its dataset on the way out. Killed halfway, the next start does crash
  recovery, and a Redis holding another application's file locks leaves them
  behind for a person to clear by hand. Sixty seconds now, overridable per
  service with `<PREFIX>_STOP_GRACE_PERIOD` in `.env`. The backup sidecar is
  deliberately left alone: its failure mode is a truncated dump file, which a
  longer grace period does not fix.

## [1.5.0] - 2026-09-03

### Added

- **Per-image version overrides.** Every pin in the `x-images` block is
  now `${<PREFIX>_IMAGE_TAG:-repo:${<PREFIX>_IMAGE_VERSION:-tag@sha256:digest}}`.
  Set `<PREFIX>_IMAGE_VERSION` in `.env` to run a different version of one
  image while every other pin stays as tested (Compose pulls that tag
  without a digest), or `<PREFIX>_IMAGE_TAG` to replace the whole
  reference as before. A deployment that sets neither is unchanged. The
  freshness job, the Trivy matrix and the fleet digest automation resolve
  the nested default before reading a pin. Needs Docker Compose v2.5 or
  newer (2022): v2.0 to v2.4 leave the inner `${...}` unexpanded and
  `docker compose up` fails with an invalid reference instead of
  deploying something unexpected.

## [1.4.0] - 2026-09-02

### Security

- **Container hardening.** Every service runs with
  `security_opt: no-new-privileges:true` (no privilege escalation via
  setuid binaries even if a process escapes its initial capability
  set). Infrastructure containers (the reverse proxy, databases,
  caches, backups) drop every Linux capability and add back only what
  their entrypoints need (bind :80/:443, chown a data directory, drop to
  the service user). Application containers keep the default capability
  set: upstream images assume it, and a wrong guess there is a boot loop
  in production, not a hardening win. CI boots the stack under these
  settings on every push.

## [1.3.0] - 2026-09-02

### Added

- **Resource limits on every service, as `.env`-overridable defaults.**
  Each service now carries memory and CPU limits plus reservations
  (`<SERVICE>_MEMORY_LIMIT`, `_CPU_LIMIT`, `_MEMORY_RESERVATION`,
  `_CPU_RESERVATION`, defaults listed in `.env.example`). Set any of
  them in `.env` and the override survives every `git pull`. The
  defaults are what CI boots the stack under, so they are known to be
  enough for a fresh install; raise a limit if a service is OOM-killed
  under your real load (`docker inspect` shows `OOMKilled=true`).

## [1.2.0] - 2026-09-02

### Fixed

- **A file changing while the data archive is written no longer marks
  the backup as failed.** GNU `tar` exits 1 when a live application
  touched a file mid-read; the archive is complete and usable. The loop
  now treats exit 1 as success (noting it in the log line) and only a
  real `tar` failure (exit 2) produces `FAILED`. CI's archive check now
  reads the file name from the `backup OK` log line instead of racing an
  archive that may still be being written.

### Added

- **`tests/e2e-backup-restore.sh`**: seven end-to-end scenarios against
  the live stack, run by CI on every push and by you locally: the
  required-variable guard fires, a backup is produced, it is a readable
  archive with real dump content (and a readable data `tar.gz` where the
  stack has one), a database outage is reported as `FAILED`, **restore
 replaces database state** (a marker row inserted after the
  baseline backup is gone after restoring it), and pruning removes only
  old files.

## [1.1.0] - 2026-09-02

### Fixed

- **A failed database dump no longer produces a silent, corrupt backup.**
  The old loop piped the dump into `gzip` and only checked `gzip`'s exit
  status, so a dump that failed halfway (database down, wrong password,
  disk full) still left a small `.gz` that looked like a backup. The loop
  now runs with `pipefail`, logs `Database backup OK: <file> (<bytes>
  bytes)` or `Database backup FAILED` per cycle, keeps a failed dump as
  `<file>.failed` for diagnosis, and prunes only its own files. Retention
  set to `0` disables pruning instead of deleting everything.

### Added

- CI now waits for the first backup cycle and proves the produced
  archive is readable and contains a real dump header (plus a readable
  `tar.gz` for the data backup where the stack has one).

## [1.0.0] - 2026-08-31

First semver release. Brings this template to the fleet standard established
in [keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose)
v1.2.0.

### Security

- **Credentials untracked from git.** The repository previously shipped a
  tracked `.env` with generated-looking passwords published on GitHub.
  `.env` is now gitignored; `.env.example` ships `change_me_*` placeholders
  with generation commands, and the compose file fails fast via `${VAR:?}`
  when required secrets are unset.
- **Gitea bumped 1.25 → 1.27.3** (`gitea/gitea:1.27.3@sha256:87a67ee0…`).
- **Traefik bumped 3.2 → 3.7**: Traefik 3.2's Docker client cannot talk
  to Docker Engine 29 (provider retry loop, silent 404s on current hosts).
- **All three images pinned by `tag@sha256:digest`** (`postgres:15`
  digest-pinned; PostgreSQL major deliberately unchanged).

### Changed

- **Image pins live in the compose file as interpolation defaults**
  (`x-images` block): `git pull` alone delivers the tested version
  combination; `.env` carries only secrets and deliberate overrides.
- Operational variables now have compose-level defaults: the minimal
  `.env` is secrets and hostnames only.
- Backup-loop variables escaped (`$$VAR`) for runtime resolution.

### Added

- **Deployment Verification workflow**: shellcheck + actionlint; Trivy
  scans of all three pinned images; weekly `check-pin-freshness` (digest
  drift + Gitea and Traefik release lag); deploy-and-test that stands up
  the full stack with ephemeral credentials and requires `/api/healthz`
  to answer through Traefik.

### Fixed

- Shellcheck findings in both restore scripts.

[Unreleased]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.31...HEAD
[2.0.31]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.30...v2.0.31
[2.0.30]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.29...v2.0.30
[2.0.29]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.28...v2.0.29
[2.0.28]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.27...v2.0.28
[2.0.27]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.26...v2.0.27
[2.0.26]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.25...v2.0.26
[2.0.25]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.24...v2.0.25
[2.0.24]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.23...v2.0.24
[2.0.23]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.22...v2.0.23
[2.0.22]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.21...v2.0.22
[2.0.21]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.20...v2.0.21
[2.0.20]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.19...v2.0.20
[2.0.19]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.18...v2.0.19
[2.0.18]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.17...v2.0.18
[2.0.17]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.16...v2.0.17
[2.0.16]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.15...v2.0.16
[2.0.15]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.14...v2.0.15
[2.0.14]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.13...v2.0.14
[2.0.13]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.12...v2.0.13
[2.0.12]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.11...v2.0.12
[2.0.11]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.10...v2.0.11
[2.0.10]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.9...v2.0.10
[2.0.9]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.8...v2.0.9
[2.0.8]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.7...v2.0.8
[2.0.7]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.6...v2.0.7
[2.0.6]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.1]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.9.0...v2.0.0
[1.9.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.8.6...v1.9.0
[1.8.4]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.8.3...v1.8.4
[1.8.3]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.8.2...v1.8.3
[1.8.2]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.8.1...v1.8.2
[1.8.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.7.0...v1.8.0
[1.7.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.6.0...v1.7.0
[1.6.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.2.0...v1.3.0
[1.2.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/heyvaldemar/gitea-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
