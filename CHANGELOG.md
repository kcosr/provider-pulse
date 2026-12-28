# Changelog

All notable changes to Provider Pulse are documented here. The project follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added

- Monitor Antigravity quotas through `agy`, with Gemini weekly first and the
  other reported weekly and five-hour meters available on the account card.
- Codex status now includes banked reset-credit counts and available detail
  records from the structured app-server API without redeeming them.
- Accounts can hide exact normalized usage-window IDs through strict operator
  configuration; hidden windows are excluded from status, baselines, and reset
  scheduling. The example hides the GPT-5.3-Codex-Spark bucket.
- Seven-day quota windows now include a seven-cell elapsed-time bar, with the
  current day partially filled toward the provider-reported reset.
- Dashboard quota bars show capacity consumed since an owner-only,
  server-persisted snapshot. A global action replaces the snapshot, first
  successful readings seed missing baselines, and provider resets rebase only
  the affected quota window.
- Each percentage row displays when its comparison snapshot was captured.
- The wide-screen dashboard now uses three account columns and includes a
  remembered toggle that redacts account labels and identity text.

### Fixed

- Restore Claude usage polling for updated weekly headings and timezone-aware
  reset times in the CLI usage panel.
- Codex usage polling now refreshes an expired OAuth access token before
  requesting quota data instead of surfacing a generic app-server RPC failure.
- Reset-aware heartbeats now retain a duration-based next-reset estimate when
  the immediate post-heartbeat usage poll omits or fails to return `resetsAt`.
  Later provider timestamps replace the estimate, and startup repairs handled
  inactive windows without overwriting newer scheduler state.
- Prevented reset-aware scheduler verification polls from deadlocking when
  they report their observed reset back to the scheduler mutation queue.
- Treated fully reset, inactive provider windows without a reset timestamp as
  eligible for their already-observed reset instead of reporting them as
  unhealthy.
- Placed Claude's positional heartbeat prompt before the variadic
  `--mcp-config` option so it is not misread as a configuration filename.

## 0.1.0 - 2026-08-12

Initial release.

### Added

- Compact local dashboard and normalized JSON status API.
- Multiple isolated Codex, Claude, and Grok account monitors.
- Structured Codex usage polling and tmux-backed Claude and Grok polling.
- Manual, bulk, and reset-aware native CLI and Pi heartbeats.
- Expected-identity checks, bounded diagnostics, and owner-only local state.
- Optional structured Fireworks account, quota, and monthly-spend polling.
- Hardened loopback action API and systemd user-service example.
