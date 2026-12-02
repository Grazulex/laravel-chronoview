# Changelog

All notable changes to this project will be documented in this file.

## [0.4.0](https://github.com/Grazulex/laravel-chronoview/releases/tag/v0.4.0) (2026-12-02)

### Security

- Captured task output is read from its kept tail only, so a huge output can no longer exhaust memory and stop the other tasks of the minute.
- The `allowed_emails` dashboard allow-list requires a verified email when the user model implements `MustVerifyEmail`.

### Fixed

- A status or health filter sent as an array is ignored instead of causing a 500 error.
- With `record.max_output = 0`, only the truncation marker is kept.

## [0.2.0](https://github.com/Grazulex/laravel-chronoview/releases/tag/v0.2.0) (2026-10-08)

### Changed

- **Minimum PHP version is now 8.4**: PHP 8.3 is no longer supported (#6)
- CI test matrix now runs PHP 8.4 and 8.5 (#6)

## [0.1.1](https://github.com/Grazulex/laravel-chronoview/releases/tag/v0.1.1) (2026-09-24)

### Bug Fixes

- Run now refuses a task restricted with `environments()` outside its environments, and the button is hidden there ([#3](https://github.com/Grazulex/laravel-chronoview/issues/3))
- tasks restricted with `environments()` are no longer flagged missed in the other environments; the task page says they are not scheduled here ([#4](https://github.com/Grazulex/laravel-chronoview/issues/4))

## [0.1.0](https://github.com/Grazulex/laravel-chronoview/releases/tag/v0.1.0) (2026-09-20)

### Features

- record every scheduler run (status, trigger, due time, duration, exit code, host, output, exception) by listening to the native scheduler events
- automatic sync of the schedule (type, readable name, cron in plain English, timezone, `runInBackground` / `withoutOverlapping` / `onOneServer` flags)
- human-readable cron descriptions for common expressions, with the raw expression as fallback
- missed-run detection and stale-run closing (`chronoview:check`, scheduled every minute by the package)
- per-host scheduler heartbeat with a red banner when `schedule:run` stopped
- dashboard: overview, tasks list with health filter, task detail with sparkline and paginated history, run detail with output and exception
- Run now (queued job) and Pause / Resume without redeploying
- public events `TaskRunFailed`, `TaskRunMissed`, `SchedulerDown` — `SchedulerDown` is dispatched once per outage, and again only after the host has beaten again
- commands `chronoview:install`, `chronoview:sync`, `chronoview:check`, `chronoview:prune`
- Resume records `resumed_at` so a task freshly unpaused is never flagged with a false missed run for the minutes it was paused
- embedded Alpine.js 3.17.3, no CDN
- email allow-list authorization (`CHRONOVIEW_ALLOWED_EMAILS`, `CHRONOVIEW_GUARD`)
- task description and source file on the task page
