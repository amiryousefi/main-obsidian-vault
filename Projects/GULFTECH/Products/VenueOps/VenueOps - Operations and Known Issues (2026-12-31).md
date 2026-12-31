---
created: 2026-12-31
updated: 2026-12-31
status: draft
tags:
  - gulftech
  - gulftech/venueops
---

# VenueOps - Operations and Known Issues (2026-12-31)

Snapshot from Haj A's read-only check of both live servers on 2026-12-31, compared with `OxinGame-dev/oxin-automation`. See [[VenueOps - Architecture]] for topology and stack. Contains no credentials or personal data.

## Deploy state per server

| | `oxin-services.ir` (production) | `branches.oxin-services.ir` |
|---|---|---|
| Branches served | Punak | Golestan, Star Mall, Mirfendereski, Khaneh Esfahan (one app), plus an idle Punak copy |
| Running commit | `d1c6b34` on `main`, deployed **2026-12-04** | `9b07da8` from **2026-10-10** |
| Live deploy method | Manual: `scripts/deploy-production-server.sh`. Production GitHub runner is **inactive**. | GitHub Actions workflow on push to `branches-version`, runs `scripts/deploy-branches-server.sh` |
| Migrations | Manual after deploy | Automatic during deploy |
| Backup before deploy | Always: MySQL and MongoDB dumps to zip files under `/root`; also nightly ParsPack snapshots | Optional MySQL backup, only with `RUN_DB_BACKUP=1` |
| Scheduler | Cron entry **commented out** | Runs through cron |
| Release directory | `/var/www/production/current` | `/var/www/branches/current` |

- Both servers keep 3 releases. Punak on the main domain and the other branches on the branches domain is Haj A's mapping **(inferred)**.
- Production's `d1c6b34` is the latest commit on OxinGame `main` (PR #355). The branches server is about two months behind production.
- The repository defines a production workflow triggered by pushes to `production` on a self-hosted runner. Live, production is deployed manually; that is the observation that reflects current practice.

## Known issues

| # | Issue | Details |
|---|---|---|
| 1 | Stuck enrichment queue on branches server | About **3.09M** queued `icafe_enrich` jobs. The branches worker doesn't process that queue. The repo has a separate enrich-worker template in `deploy/supervisor/oxin-automation-enrich-worker.conf`, written for the production path. |
| 2 | Production scheduler disabled | Production's scheduler cron entry is commented out, so scheduled jobs may not run there: iCafe sync, billing imports, revenue recalculation, daily reports, birthday SMS, ticket auto-close, and others. `routes/console.php` says production root cron is disabled until Phase 9 go-live. |
| 3 | Failed jobs | **1,284** on main (19 of them in December), mostly iCafe enrichment and payment notifications; **366** on branches. |
| 4 | Application errors | Since 2026-12-25: **522** errors on main and **50** on branches, from iCafe sync, SMS, and Livewire type errors. |
| 5 | Large log file | Main `laravel.log` is about **131 MB**. |
| 6 | Duplicate open sessions | Nothing prevents two open sessions on one station. On **2026-12-19**, a duplicate open session (143823) blocked Start on Simulator 10 and was closed by hand. No duplicates were present at the time of the check. |
| 7 | Stale CI paths | `.github/workflows/deploy-to-production-server.yml` and `.gitlab-ci.yml` still use the legacy path `/var/www/html/oxin-automation`. The production workflow also runs migrations and `db:seed --force` there, unlike the current manual script. |
| 8 | Version drift between servers | The branches server has been on the 2026-10-10 commit since then, while production runs the 2026-12-04 commit. There is no data sync between the two deployments. |

## Suggested fixes

1. **Enrichment backlog:** stop new unnecessary enrichment jobs from piling up on the branches server. Decide whether the 3.09M jobs are still needed; drop obsolete ones in batches, and add a rate-limited `icafe_enrich` worker for the branches path in Supervisor. Add an alert on queue depth.
2. **Production scheduler:** finish the Phase 9 review and enable the production cron against `/var/www/production/current`, or document which jobs are run manually. Monitor that the scheduler heartbeat runs on both servers.
3. **Failed jobs and errors:** group the failures by cause, fix the recurring iCafe, SMS, payment-notification, and Livewire errors, retry only the jobs that are safe to retry, and prune old failed-job records.
4. **Log rotation:** switch Laravel to the daily log channel with a retention limit, or add logrotate, and archive the 131 MB file.
5. **Duplicate sessions:** make session start check for an existing open session inside a transaction with a row lock on the station, and add a database constraint where possible. Add a test for two simultaneous starts.
6. **CI and deploys:** point the production workflow at `scripts/deploy-production-server.sh` or retire it, and delete the legacy `.gitlab-ci.yml`. Document one actual deploy process.
7. **Bring branches up to date:** deploy the current `main` to the branches server through `branches-version` after taking a backup, and make branches pre-deploy backups mandatory.
8. **Cleanup:** review the idle Punak copy on the branches server and update the outdated `docs/multi-branch-plan.md`.

---
Back to [[VenueOps]] · [[GULFTECH]]
